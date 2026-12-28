# 🌐 Troubleshooting Lab: Nobody Can Reach the Server (`vlan-fix-svi-shutdown`)

![Platform](https://img.shields.io/badge/Platform-ServerAcademy-red)
![Switch](https://img.shields.io/badge/Switch-SAS--2400--24T_(Layer_3)-blue)
![Status](https://img.shields.io/badge/Status-Resolvido-brightgreen)
![Protocol](https://img.shields.io/badge/Routing-Inter--VLAN_(SVI)-orange)

Documentação completa do laboratório **Nobody can reach the server**, onde a intranet hospedada no servidor `srv1` (VLAN 30) estava inacessível para todos os usuários da rede devido à interface virtual (**SVI `Vlan30`**) estar administrativamente desativada (`shutdown`) no switch Layer 3 `sw1`.

---

## 📋 O Chamado (Ticket)

> *"The intranet is down for the whole office. The server team says srv1 is up."*

### 🎯 Objetivos do Lab
1. Reproduzir o problema de conectividade.
2. Identificar a causa raiz.
3. Corrigir o problema sem quebrar as demais regras (como o isolamento da VLAN Guest) e salvar as alterações no switch.

---

## 🗺️ Topologia da Rede (Mermaid)

```mermaid
graph TB
    subgraph SW["Switch Layer 3: sw1 (SAS-2400-24T)"]
        SVI10["SVI Vlan10<br/>10.0.10.1/24<br/>(UP/UP)"]
        SVI20["SVI Vlan20<br/>10.0.20.1/24<br/>(UP/UP | ACL: GUEST-IN)"]
        SVI30["SVI Vlan30<br/>10.0.30.1/24<br/>(Antes: ADMIN DOWN ❌<br/>Depois: UP/UP ✅)"]
        SWCORE(("ip routing<br/>(Inter-VLAN)"))
        SVI10 --- SWCORE
        SVI20 --- SWCORE
        SVI30 --- SWCORE
    end

    subgraph V10["VLAN 10 — Staff (10.0.10.0/24)"]
        STAFF1["🖥️ staff1 (Windows)<br/>10.0.10.11<br/>MAC: 02:00:5e:10:00:01"]
        STAFF2["🐧 staff2 (Linux)<br/>10.0.10.12<br/>MAC: 02:00:5e:10:00:02"]
    end

    subgraph V20["VLAN 20 — Guest (10.0.20.0/24)"]
        GUEST1["🖥️ guest1 (Windows)<br/>10.0.20.11<br/>MAC: 02:00:5e:10:00:03"]
        GUEST2["🐧 guest2 (Linux)<br/>10.0.20.12<br/>MAC: 02:00:5e:10:00:04"]
    end

    subgraph V30["VLAN 30 — Servers (10.0.30.0/24)"]
        SRV1["🗄️ srv1 (Linux / Nginx 1.24.0)<br/>10.0.30.10<br/>MAC: 02:00:5e:10:00:05"]
    end

    SW -- "Gi1/0/1 (Access V10)" --- STAFF1
    SW -- "Gi1/0/2 (Access V10)" --- STAFF2
    SW -- "Gi1/0/3 (Access V20)" --- GUEST1
    SW -- "Gi1/0/4 (Access V20)" --- GUEST2
    SW -- "Gi1/0/5 (Access V30)" --- SRV1

    style SVI30 fill:#1e3a5f,stroke:#22c55e,stroke-width:2px,color:#fff
    style SVI10 fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fff
    style SVI20 fill:#831843,stroke:#ec4899,stroke-width:2px,color:#fff
    style SRV1 fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#fff
```

---

## 📊 Tabela de Endereçamento e Interfaces

| Dispositivo | SO / Função | Interface (`sw1`) | VLAN | Endereço IP | Gateway | Endereço MAC |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **`staff1`** | Windows (Host) | `Gi1/0/1` | 10 (`Staff`) | `10.0.10.11/24` | `10.0.10.1` | `02:00:5e:10:00:01` |
| **`staff2`** | Linux (Host) | `Gi1/0/2` | 10 (`Staff`) | `10.0.10.12/24` | `10.0.10.1` | `02:00:5e:10:00:02` |
| **`guest1`** | Windows (Host) | `Gi1/0/3` | 20 (`Guest`) | `10.0.20.11/24` | `10.0.20.1` | `02:00:5e:10:00:03` |
| **`guest2`** | Linux (Host) | `Gi1/0/4` | 20 (`Guest`) | `10.0.20.12/24` | `10.0.20.1` | `02:00:5e:10:00:04` |
| **`srv1`** | Linux (Nginx 1.24.0) | `Gi1/0/5` | 30 (`Servers`) | `10.0.30.10/24` | `10.0.30.1` | `02:00:5e:10:00:05` |

---

## 🔍 Fluxo de Troubleshooting

```mermaid
flowchart TD
    A["Início: Intranet inacessível<br/>(srv1 está online)"] --> B["1. Reconhecimento em staff2<br/>(ip a / arp -a)"]
    B --> C{"Comunicação L2<br/>na VLAN 10?"}
    C -- "Sim: ping 10.0.10.11 (0% loss)" --> D{"Roteamento para<br/>VLAN 30 (10.0.30.1 / .10)?"}
    D -- "Não: 100% loss<br/>Destination Host Unreachable<br/>curl: No route to host" --> E["2. Inspeção no switch sw1<br/>(show running / show ip int brief)"]
    E --> F["Causa Raiz Encontrada!<br/>interface Vlan30 está<br/>administratively down / shutdown"]
    F --> G["3. Correção<br/>conf t → int vlan 30 → no shutdown"]
    G --> H["4. Validação em staff2<br/>curl 10.0.30.10 → HTTP/1.1 200 OK"]
    H --> I["✅ Fim: Intranet restabelecida"]

    style F fill:#7f1d1d,stroke:#ef4444,color:#fff
    style G fill:#14532d,stroke:#22c55e,color:#fff
    style I fill:#065f46,stroke:#10b981,color:#fff
```

---

## 📝 Passo a Passo e Evidências

### 1. Reconhecimento da Rede (`staff2`)
Verificação de IP (`ip a`) e tabela ARP (`arp -a`) confirmando que o host `staff2` pertence à **VLAN 10 (`10.0.10.0/24`)**:

```bash
student@staff2:~$ ip a
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 02:00:5e:10:00:02 brd ff:ff:ff:ff:ff:ff
    inet 10.0.10.12/24 brd 10.0.10.255 scope global eth0
```

Testes de conectividade inicial:
* **Mesmo domínio (VLAN 10):** `ping -4 10.0.10.11` e `ping -4 10.0.10.12` responderam com **0% de perda de pacotes** (`time=1.0 ms` / `1.5 ms`).
* **Entre VLANs (VLAN 20):** `ping -4 10.0.20.1` teve **100% de perda** (esperado, pois a ACL `GUEST-IN` aplicada na `Vlan20` bloqueia o tráfego de retorno/acesso da Guest para a Staff). O `traceroute 10.0.20.1` parou no primeiro salto (`_gateway 10.0.10.1`).
* **Acesso ao servidor (VLAN 30):**
  * `ping -4 10.0.30.1` → **100% packet loss**
  * `ping -4 10.0.30.10` → `Destination Host Unreachable` (**100% packet loss**)
  * `curl 10.0.30.10` → `curl: (7) Failed to connect to 10.0.30.10 port 80 after 3 ms: No route to host`

### 2. Diagnóstico no Switch (`sw1`)
Ao analisar `show ip interface brief` e `show running-config`, identificamos que:
* O roteamento `ip routing` estava ativo.
* Todas as portas físicas de acesso (`Gi1/0/1` a `Gi1/0/5`) estavam **up/up**.
* A SVI **`Vlan30`** estava com o comando **`shutdown`** aplicado (`administratively down / down`).

```text
sw1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  administratively down down
Vlan10                 10.0.10.1       YES manual up                    up
Vlan20                 10.0.20.1       YES manual up                    up
Vlan30                 10.0.30.1       YES manual administratively down down
GigabitEthernet1/0/1   unassigned      YES unset  up                    up
GigabitEthernet1/0/2   unassigned      YES unset  up                    up
GigabitEthernet1/0/3   unassigned      YES unset  up                    up
GigabitEthernet1/0/4   unassigned      YES unset  up                    up
GigabitEthernet1/0/5   unassigned      YES unset  up                    up
```

### 3. Correção Aplicada
Ativação da interface virtual `Vlan30` no switch `sw1`:

```text
sw1#conf t
sw1(config)#int vlan 30
sw1(config-if)#no sh
*Dec 28 00:04:44.836: %LINK-3-UPDOWN: Interface Vlan30, changed state to up
*Dec 28 00:04:44.836: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to up
```

> **Nota de boas práticas:** Lembre-se de salvar a configuração na NVRAM com `copy running-config startup-config` (ou `write memory`) para persistir a alteração após reinicializações.

---

## 🔄 Comparativo: Antes vs. Depois da Correção

```mermaid
sequenceDiagram
    participant S2 as staff2 (10.0.10.12)
    participant SW as sw1 (L3 Switch)
    participant SRV as srv1 (10.0.30.10)

    Note over S2,SRV: ANTES (SVI Vlan30 em shutdown)
    S2->>SW: HTTP GET / PING -> 10.0.30.10
    SW--xS2: Destination Host Unreachable / No route to host

    Note over S2,SRV: DEPOIS (int vlan 30 -> no shutdown)
    S2->>SW: HTTP GET -> 10.0.30.10:80
    SW->>SRV: Encaminha via SVI Vlan30 (10.0.30.1)
    SRV-->>SW: HTTP/1.1 200 OK (nginx/1.24.0)
    SW-->>S2: <h1>Company Intranet</h1>
```

---

## 🛡️ Política de Segurança Mantida (`ACL GUEST-IN`)

A lista de controle de acesso estendida aplicada na entrada da **`Vlan20`** foi preservada conforme o requisito (*"Guests may load srv1's page and nothing else in Staff or Servers"*):

```text
ip access-list extended GUEST-IN
 10 permit tcp any host 10.0.30.10 eq www   ! Permite HTTP (porta 80) apenas para srv1
 20 deny ip any 10.0.10.0 0.0.0.255         ! Bloqueia acesso à rede Staff (VLAN 10)
 30 deny ip any 10.0.30.0 0.0.0.255         ! Bloqueia demais acessos à rede Servers (VLAN 30)
 40 permit ip any any                       ! Permite demais tráfegos
```

---

## ✅ Validação Final

Após subir a interface `Vlan30`, o acesso à intranet foi restabelecido com sucesso a partir de `staff2`:

```bash
student@staff2:~$ curl 10.0.30.10
<!DOCTYPE html>
<html>
<head>
<title>Company Intranet</title>
</head>
<body>
<h1>Company Intranet</h1>
<p>Served by srv1 in the Servers VLAN.</p>
</body>
</html>

student@staff2:~$ curl -I 10.0.30.10
HTTP/1.1 200 OK
Server: nginx/1.24.0
Date: Mon, 28 Dec 2026 00:18:43 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
ETag: "158a3283-a2"
Accept-Ranges: bytes
```