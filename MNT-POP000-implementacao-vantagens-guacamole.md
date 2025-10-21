# MNT-POP026 – Implementação e Benefícios do Apache Guacamole

## 🎯 OBJETIVO
Este documento descreve as **vantagens, arquitetura e boas práticas** de uso do **Apache Guacamole** como solução centralizada de acesso remoto em ambientes corporativos, substituindo o uso de RDP/SSH diretos, VPNs complexas e softwares pagos de acesso remoto.

---

## 🧩 DESCRIÇÃO GERAL
O **Apache Guacamole** é uma ferramenta **open source** de acesso remoto baseada em navegador (**HTML5**) que permite conexão a servidores **Windows, Linux e outros sistemas** via **RDP, SSH ou VNC**, sem necessidade de instalação de cliente local.

O acesso é feito totalmente via navegador (Chrome, Edge, Firefox, etc.), e todas as credenciais e conexões são gerenciadas por um **servidor intermediário** — garantindo segurança e rastreabilidade.

---

## 🔐 PRINCIPAIS VANTAGENS

| Categoria | Benefício | Descrição |
|------------|------------|------------|
| **Acesso Centralizado** | ✅ | Usuários acessam todos os sistemas via navegador, sem instalar nada. |
| **Segurança** | 🔒 | As credenciais RDP/SSH ficam armazenadas no servidor Guacamole, não sendo expostas ao usuário. |
| **Controle de Acesso** | 👥 | Permite criar usuários e grupos com permissões específicas por servidor ou ambiente. |
| **Auditoria Completa** | 📊 | Registra logs de acessos, tentativas e horários — essencial para compliance (LGPD, ISO 27001, SOC2). |
| **Compatibilidade** | 🖥️ | Suporte nativo a RDP (Windows), SSH (Linux) e VNC (gráficos). |
| **Custo-benefício** | 💰 | Solução gratuita e open source, substituindo TeamViewer, AnyDesk e RemoteApp em diversos cenários. |
| **Escalabilidade** | 🚀 | Suporta centenas de conexões simultâneas e múltiplos usuários. |
| **Integração Corporativa** | 🔗 | Pode integrar com LDAP, Active Directory, SSO (Keycloak, Okta), e bancos MySQL/PostgreSQL. |

---

## ⚙️ ARQUITETURA RECOMENDADA

```plaintext
Usuário → Navegador (HTML5)
        ↓
Servidor Apache Guacamole (Docker)
        ├── guacd (proxy)
        ├── MySQL (banco de credenciais e logs)
        └── Autenticação (LDAP/AD/SSO)
        ↓
Servidores internos (Windows / Linux / RDP / SSH)
```

---

## 🧱 CENÁRIOS DE USO

- **Equipes de Suporte e DevOps:** acesso centralizado a VMs e servidores internos.
- **Ambientes corporativos isolados:** acesso seguro sem abrir VPN pública.
- **Treinamentos e laboratórios técnicos:** múltiplos usuários acessando máquinas virtuais via navegador.
- **Acesso remoto para consultorias:** login controlado e temporário, sem compartilhar credenciais.

---

## 🔧 BOAS PRÁTICAS DE IMPLEMENTAÇÃO

1. **Sempre alterar o usuário padrão `guacadmin`.**
2. **Utilizar senhas fortes e/ou autenticação multifator.**
3. **Restringir o acesso à porta 8080 apenas para IPs internos ou via VPN.**
4. **Fazer backup periódico do banco `guacamole_db`.**
5. **Monitorar os logs de acesso.**
6. **Evitar expor RDP diretamente na internet – usar VPN ou túnel.**

---

## 🧠 CONCLUSÃO
O Apache Guacamole representa uma solução moderna, segura e gratuita para **gestão de acessos remotos corporativos**, oferecendo governança, rastreabilidade e praticidade.

Sua adoção reduz custos, aumenta a segurança e simplifica o acesso a servidores e aplicações internas.

---

## 🕓 HISTÓRICO DE REVISÕES

| Versão | Data | Autor | Descrição |
|---------|------|--------|-----------|
| 1.0 | 21/10/2025 | Diego Comelli da Silveira | Criação inicial do documento |

---
