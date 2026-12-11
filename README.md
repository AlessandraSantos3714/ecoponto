# ♻️ EcoPonto — Sistema de Gestão de Coleta Seletiva

Aplicação base desenvolvida em **Laravel 12** + **SQLite** para a avaliação prática de recuperação da disciplina de **Desenvolvimento de Sistemas Web**.

---

## Como executar o projeto localmente

Siga os passos abaixo no terminal após criar seu repositório a partir deste template e cloná-lo na sua máquina:

1. **Instale as dependências do PHP:**
```bash
   composer install

```

2. **Configure o arquivo de ambiente e gere a chave da aplicação:**
```bash
cp .env.example .env
php artisan key:generate

```

3. **Crie as tabelas e popule o banco de dados SQLite:**
```bash
php artisan migrate --seed

```

*(Caso o terminal pergunte se deseja criar o arquivo `database.sqlite`, digite `yes` ou pressione `Enter`).*
4. **Inicie o servidor local:**
```bash
php artisan serve

```

Acesse no navegador: **http://127.0.0.1:8000**

---

## Checklist de Entregas da Avaliação

* [x] Criar repositório a partir deste template e montar quadro Kanban no **GitHub Projects**.
* [x] Preencher a seção **Documentação da Evolução** abaixo (Requisitos, Regra de Negócio e DER).
* [x] Criar Model, Migration e Controller para `Descarte` com relacionamento `1:N` (`PontoColeta` -> `Descarte`).
* [ ] Implementar cadastro de descartes com validação (`peso_kg > 0`), bloqueio para pontos inativos e soma total arrecadada na listagem.

---

## Documentação da Evolução *(Preencher durante exame)*

### 1. Requisitos Funcionais (RF)

* **RF01:** *O sistema deve perimtir cadastrar pontos com os dados: nome do ponto, bairro e tipo de residuo.*
* **RF02:** *O sistema deve permitir o descarte dos pontos cadastrados.*

### 2. Regra de Negócio (RN)

* **RN01:** * Somente os pontos que não estão inativos podem ser executado*

### 3. Diagrama Entidade-Relacionamento (DER)

*(Atualize o diagrama abaixo incluindo a entidade `DESCARTE` e seu relacionamento com `PONTO_COLETA`)*

```mermaid
erDiagram
    PONTO_COLETA {
        int id PK
        string nome
        string bairro
        string tipo_residuo
        boolean ativo
    }

    DESCARE {
        int id 
        foreingId ponto_coleta_id
        string cidadao_nome
        decimal peso_kg (8,2)
    }
 
 (descarte)ponto_coleta_id -> id(ponto_coleta)
```
