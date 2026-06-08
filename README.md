# 🚀 DevOps Monitoring Project

Projeto prático de DevOps para monitoramento de aplicações utilizando **Flask**, **Docker**, **Prometheus** e **Grafana**.

## 📋 Sobre o Projeto

Este projeto simula um ambiente de monitoramento real onde:

- Uma aplicação Flask disponibiliza métricas.
- O Prometheus coleta essas métricas automaticamente.
- O Grafana exibe dashboards para visualização dos dados.

---

## 🛠️ Tecnologias Utilizadas

- Python
- Flask
- Docker
- Docker Compose
- Prometheus
- Grafana

---

## 📁 Estrutura do Projeto

```text
monitoring-project/
│
├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── prometheus/
│   └── prometheus.yml
│
├── docker-compose.yml
│
└── README.md
```

---

## 🚀 Como Executar

### 1. Clonar o repositório

```bash
git clone https://github.com/rguinalz/monitoring-project.git
cd monitoring-project
```

### 2. Iniciar os containers

```bash
docker compose up -d
```

### 3. Verificar se os containers estão rodando

```bash
docker ps
```

---

## 🌐 Acessar os Serviços

| Serviço | URL |
|----------|----------|
| Aplicação Flask | http://localhost:5000 |
| Métricas | http://localhost:5000/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

---

## 🔐 Login Grafana

```text
Usuário: admin
Senha: admin
```

---

## 📊 Métrica Monitorada

A aplicação possui um contador de requisições:

```text
app_requests_total
```

Cada acesso à página principal incrementa esse contador.

---

## 🧪 Teste Rápido

Acesse várias vezes:

```text
http://localhost:5000
```

Depois consulte a métrica:

```text
http://localhost:5000/metrics
```

Ou visualize os dados diretamente no Grafana.

---

## 📚 Conceitos Aprendidos

- Containerização com Docker
- Docker Compose
- Monitoramento de aplicações
- Coleta de métricas com Prometheus
- Criação de dashboards com Grafana
- Observabilidade

---

## 👨‍💻 Autor

**Ronaldo Guinalz Filho**

Estudante de Cloud Computing e DevOps.