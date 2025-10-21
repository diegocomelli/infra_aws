# MNT-POP026 – Instalação e Configuração do Apache Guacamole via Docker (AWS Ubuntu EC2)

## 🎯 Objetivo
Implantar o **Apache Guacamole** (acesso remoto via navegador para RDP/SSH) em uma instância **Ubuntu AWS EC2**, com containers Docker isolados e persistência em MySQL, garantindo conectividade imediata e funcional.

---

## ⚙️ 1. Pré-requisitos
- Instância **Ubuntu 22.04+** (t4g.medium ou superior)
- **Docker** e **Docker Compose** instalados:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose
sudo systemctl enable docker && sudo systemctl start docker
```
- **Porta 8080** aberta no **Security Group** da instância

---

## 🧰 2. Estrutura de diretórios
```bash
mkdir ~/guacamole && cd ~/guacamole
```

---

## 📁 3. Criação do arquivo `docker-compose.yml`

```bash
sudo tee ~/guacamole/docker-compose.yml > /dev/null <<'EOF'
version: "3.8"

services:
  mysql:
    image: mysql:8
    container_name: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: guacamole_db
      MYSQL_USER: guacamole_user
      MYSQL_PASSWORD: guacamole_password
    volumes:
      - ./mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -proot | grep 'mysqld is alive'"]
      interval: 10s
      timeout: 5s
      retries: 5

  guacd:
    image: guacamole/guacd
    container_name: guacd
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "netstat -an | grep 4822 > /dev/null; exit 0"]
      interval: 10s
      timeout: 5s
      retries: 5

  guacamole:
    image: guacamole/guacamole
    container_name: guacamole
    restart: always
    depends_on:
      mysql:
        condition: service_healthy
      guacd:
        condition: service_started
    environment:
      GUACD_HOSTNAME: guacd
      MYSQL_HOSTNAME: mysql
      MYSQL_PORT: 3306
      MYSQL_DATABASE: guacamole_db
      MYSQL_USERNAME: guacamole_user
      MYSQL_PASSWORD: guacamole_password
    ports:
      - "8080:8080"
    volumes:
      - /opt/guacamole/config:/etc/guacamole
EOF
```

---

## 📄 4. Criação do arquivo `guacamole.properties`

```bash
sudo mkdir -p /opt/guacamole/config
sudo tee /opt/guacamole/config/guacamole.properties > /dev/null <<'EOF'
mysql-hostname: mysql
mysql-port: 3306
mysql-database: guacamole_db
mysql-username: guacamole_user
mysql-password: guacamole_password
EOF
```

---

## ⚙️ 5. Subir os containers

```bash
cd ~/guacamole
sudo docker-compose down -v
sudo docker-compose up -d
```

Verifique se todos estão saudáveis:

```bash
sudo docker ps
```

Saída esperada:
```
guacamole  Up (healthy)
mysql      Up (healthy)
guacd      Up (healthy)
```

---

## 🗄️ 6. Inicializar o banco de dados Guacamole

```bash
sudo docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --mysql > initdb.sql
sudo docker cp initdb.sql mysql:/initdb.sql
sudo docker exec -it mysql mysql -u root -proot guacamole_db < /initdb.sql
```

Valide as tabelas:

```bash
sudo docker exec -it mysql mysql -u root -proot -e "USE guacamole_db; SHOW TABLES;"
```

Saída esperada: 23 tabelas (`guacamole_user`, `guacamole_entity`, etc.)

---

## 🔁 7. Reiniciar o container Guacamole

```bash
sudo docker restart guacamole
```

Verifique se o módulo MySQL foi carregado:

```bash
sudo docker logs guacamole | grep -i mysql | tail -n 20
```

✅ Deve aparecer:
```
INFO  ... MySQL Authentication loaded.
```

---

## 🌐 8. Acessar via navegador

Acesse:
```
http://<IP_DA_INSTANCIA>:8080/guacamole
```

Credenciais padrão:
```
Usuário: guacadmin
Senha: guacadmin
```

Altere a senha após o login (**Settings → Users**).

---

## 🔍 9. Teste de conectividade interna (opcional)

```bash
sudo docker exec -it guacamole bash -c "apt update >/dev/null 2>&1 && apt install -y netcat >/dev/null 2>&1 && nc -zv mysql 3306"
```

Resultado esperado:
```
Connection to mysql 3306 port [tcp/mysql] succeeded!
```

---

## 🚀 10. Configurar conexões RDP e SSH

1. No painel Guacamole → **Nova conexão**
2. Selecione:
   - **Protocolo:** RDP (Windows) ou SSH (Linux)
   - **Hostname/IP:** instância de destino
   - **Porta:** 3389 (RDP) ou 22 (SSH)
   - **Usuário/Senha:** credenciais do destino

Salve e conecte.

---

## 🔧 11. Correções aplicadas
Durante a primeira implantação, ocorreram erros de conexão porque:
- O MySQL não estava inicializado com o schema (`initdb.sql`).
- O arquivo `guacamole.properties` estava ausente.
- A senha root estava inconsistente.

✅ Na versão final, foi resolvido ao:
- Padronizar senhas (`root` e `guacamole_password`)
- Criar manualmente `/opt/guacamole/config/guacamole.properties`
- Inicializar o schema do banco antes do restart do Guacamole

---

## ✅ Verificação final
Tudo estará funcional quando:
```bash
sudo docker ps
```
mostrar os três containers **Up (healthy)**, e o acesso `http://<IP>:8080/guacamole` autenticar corretamente.

---

### 📘 Histórico de revisões
| Versão | Data | Autor | Descrição |
|----------|------|--------|--------------|
| 1.0 | 21/10/2025 | Diego Comelli da Silveira | Criação do POP funcional para implantação do Apache Guacamole via Docker |
