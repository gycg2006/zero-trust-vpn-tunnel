# Safe Tunnel: Conectividade Híbrida e Isolamento de Infraestrutura com WireGuard

Este projeto implementa um túnel seguro (VPN) ponto-a-ponto entre um ambiente local e uma VPS na nuvem. O objetivo principal é permitir o acesso a serviços críticos, neste caso, um banco de dados MongoDB, sem expor portas sensíveis à internet pública, utilizando o protocolo WireGuard para garantir performance e criptografia de ponta.

## 🧠 Conceitos e Reflexões Técnicas
#### 1. Comunicação Peer-to-Peer (P2P) vs. Cliente-Servidor

Nesse contexto, diferente das VPNs tradicionais, o WireGuard trata cada ponta como um Peer. Isso significa que ambos podem iniciar ou receber dados. 

Dessa forma, cada Peer possui um par de chaves (pública e privada); se uma mensagem chega de um endpoint cuja chave pública não é conhecida, a VPS simplesmente a descarta, agindo como um "buraco negro" para scans de rede maliciosos.

#### 2. TCP vs. UDP

O WireGuard opera sobre UDP.

**TCP**: Focado em integridade e ordem, exige um handshake (conexão prévia) e retransmissão de pacotes perdidos.

**UDP**: Focado em velocidade e baixa latência. Não garante entrega, mas o WireGuard compensa isso na camada de criptografia e aplicação, resultando em um túnel muito mais rápido que o OpenVPN (TCP).

#### 3. A Lógica do Endpoint e NAT Traversal
Uma das maiores vantagens deste projeto é que a máquina local não precisa de um IP público.

**Endpoint**: É o endereço real (IP:Porta) onde os dados devem chegar. A máquina local precisa do Endpoint da VPS para encontrar o servidor.

**Endpoint Roaming**: A VPS não precisa saber o IP local inicialmente. Pela natureza do protocolo IP e do WireGuard, ela descobre seu endereço através do primeiro pacote recebido e atualiza o destino de retorno automaticamente.

#### 4. IP Forwarding

O Kernel do Linux, por segurança, descarta pacotes que chegam por uma interface (como a wg0) mas que são destinados a outra (como a rede interna do Docker).

Para que o tráfego "pule" do túnel para dentro do container do MongoDB, habilitamos o **net.ipv4.ip_forward=1**. Isso transforma sua VPS em um roteador inteligente.

## 🛠️ Implementação da Infraestrutura (VPS)

#### Preparação do Host
```Bash
# Atualização e Instalação do Docker
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose-v2 wireguard-tools -y

echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
#### Estrutura de Arquivos
```Plaintext
~/vpn-project/
├── docker-compose.yml
└── wireguard/
    └── wg0.conf
```
#### Docker Compose (docker-compose.yml)

O MongoDB é configurado em uma rede isolada, sem mapeamento de portas para o IP público da VPS.

```YAML
version: '3.8'
services:
  wireguard:
    image: linuxserver/wireguard:latest
    container_name: wireguard
    cap_add: [NET_ADMIN, SYS_MODULE]
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Sao_Paulo
    volumes:
      - ./wireguard:/config
      - /lib/modules:/lib/modules
    ports:
      - 51820:51820/udp
    sysctls:
      - net.ipv4.ip_forward=1
    networks:
      vpn_net:
        ipv4_address: 172.20.0.2

  mongodb:
    image: mongo:latest
    container_name: mongodb
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=suasenha
    volumes:
      - ./mongodb_data:/data/db
    networks:
      vpn_net:
        ipv4_address: 172.20.0.3

networks:
  vpn_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
```
## 🛠️ Implementação da Infraestrutura (VPS)

#### Preparação da máquina local
```Bash
# Atualização e Instalação do Wireguard
sudo apt update && sudo apt upgrade -y
sudo apt install wireguard-tools -y
```

## 🔒 Configuração dos Peers 
#### Geração de Chaves

```Bash
wg genkey | tee private.key | wg pubkey > public.key
```
#### Protegendo as Chaves Privadas
A segurança do túnel WireGuard depende inteiramente do sigilo das chaves privadas. Se um usuário não autorizado tiver acesso ao seu arquivo private.key ou ao wg0.conf, ele poderá descriptografar o tráfego ou se passar por um nó legítimo na rede.

#### Controle de Acesso Estrito

No Linux, arquivos recém-criados podem ter permissões de leitura para outros usuários ou grupos. Devemos restringir o acesso para que apenas o dono do arquivo possa visualizá-lo.
```Bash
# Navegue até o diretório de configuração
cd /etc/wireguard/ 

# Ajusta as permissões
sudo chmod 600 private.key
sudo chmod 600 wg0.conf

# Verifica se as permissões foram aplicadas
ls -l
```
#### Configuração da VPS (wireguard/wg0.conf)

Aqui implementamos as regras de firewall (iptables) para garantir que o banco só fale com a VPN.

``` Ini, TOML
[Interface]
Address = 10.0.0.1/24
PrivateKey = <CHAVE_PRIVADA_DA_VPS>
ListenPort = 51820

# Redireciona tráfego da porta 27017 para o container MongoDB
PostUp = iptables -t nat -A PREROUTING -p tcp -d 10.0.0.1 --dport 27017 -j DNAT --to-destination 172.20.0.3:27017

# Permite acesso apenas via IP interno da VPN e bloqueia o resto
PostUp = iptables -I INPUT -i wg0 -s 10.0.0.2 -p tcp --dport 27017 -j ACCEPT
PostUp = iptables -A INPUT -p tcp --dport 27017 -j DROP

[Peer]
PublicKey = <CHAVE_PUBLICA_LOCAL>
AllowedIPs = 10.0.0.2/32
```

#### Configuração da Máquina Local (/etc/wireguard/wg0.conf)

Roteadores domésticos costumam fechar "portas de saída" inativas após alguns segundos para economizar memória e reforçar a segurança.

Se o túnel ficar ocioso, o roteador da sua casa esquece o caminho de volta, e a VPS não conseguirá mais enviar dados para você.

O parâmetro **PersistentKeepalive = 25** faz com que sua máquina envie um "oi" (pacote vazio) para a VPS a cada 25 segundos, garantindo que o seu roteador mantenha o túnel aberto permanentemente.

``` Ini, TOML
[Interface]
Address = 10.0.0.2/24
PrivateKey = <CHAVE_PRIVADA_LOCAL>

[Peer]
PublicKey = <CHAVE_PUBLICA_DA_VPS>
Endpoint = <IP_PUBLICO_DA_VPS>:51820
AllowedIPs = 10.0.0.0/24
# Envia pacotes a cada 25s para manter o NAT do roteador aberto
PersistentKeepalive = 25
```

## 🚀 Operação e Automação
VPN Sempre Ativa
Para garantir que o túnel suba automaticamente após um reboot:

```Bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```
#### Comandos de Verificação

**Status do Túnel:** sudo wg show

**Teste de Conectividade:** ping 10.0.0.1

**Teste de Porta:** nc -zv 10.0.0.1 27017

## 📝 Conclusão

#### Estrutura do Projeto
```Plaintext
                            CASA / LOCAL                                NUVEM (VPS)
                        +-----------------+             +---------------------------------------+
                        |  Máquina Local  |             |             Endereço Público          |
                        |  (10.0.0.2)     |             |              (200.x.x.x)              |
                        +-------+---------+             +-------------------+-------------------+
                                |                                           |
                                |      Túnel Criptografado (UDP 51820)      |
                                +===========================================> [ Firewall Externo  ]
                                |      (Persistent Keepalive: 25s)          | [ Porta 51820 Open  ]
                                |                                           | [ Porta 27017 Closed]
                                |                                             +---------+---------+
                                |                                                       |
                        +-------v---------+                                   +---------v---------+
                        |  Interface wg0  |                                   |   Interface wg0   |
                        |   (WireGuard)   |                                   |    (10.0.0.1)     |
                        +-----------------+                                   +---------+---------+
                                                                                        |
                                                                               [ Regras IPTables ]
                                                                               [ DNAT / Forward  ]
                                                                                        |
                                                                              +---------v---------+
                                                                              |  Rede Docker      |
                                                                              |  (172.20.0.0/24)  |
                                                                              +---------+---------+
                                                                                        |
                                                                              +---------v---------+
                                                                              | Container MongoDB |   
                                                                              |   (172.20.0.3)    |
                                                                              +-------------------+
 
```
Este projeto demonstra a viabilidade de criar uma infraestrutura de nuvem híbrida com custo zero de software, utilizando ferramentas robustas. 

O isolamento do banco de dados via IPTables e Docker Networks garante que, mesmo que o IP público da VPS seja descoberto, o serviço de dados permaneça inacessível para qualquer um fora da rede privada **10.0.0.0/24**.
