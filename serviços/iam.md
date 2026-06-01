# 🔐 IAM — Identity and Access Management

---

## O que é?

IAM é o serviço da AWS para gerenciar **quem pode fazer o quê** na sua conta.  
É **gratuito** e global (não fica em uma região específica).

---

## Componentes principais

| Componente | Para que serve |
|---|---|
| **Users** | Representa uma pessoa ou sistema |
| **Groups** | Agrupa usuários com mesmas permissões |
| **Roles** | Permissão temporária (para serviços ou usuários externos) |
| **Policies** | Documento JSON que define as permissões |

---

## Regras de ouro do IAM

- **Nunca use a conta root** para tarefas do dia a dia
- **Ative MFA** na conta root obrigatoriamente
- **Princípio do menor privilégio** — dê só o que for necessário
- Permissões são **negadas por padrão** (deny all)

---

## Tipos de policy

| Tipo | Descrição |
|---|---|
| **AWS Managed** | Criada e mantida pela AWS |
| **Customer Managed** | Você cria e mantém |
| **Inline** | Embutida diretamente no usuário/grupo/role |

---

## Palavras-chave para a prova

- `Least Privilege`
- `MFA`
- `Root Account`
- `IAM Role` (para EC2 acessar S3, por exemplo)
- `Access Key` (para acesso programático via CLI/SDK)

---

> 📌 **Dica de prova:** Questões de IAM costumam envolver "qual a forma mais segura de conceder acesso". A resposta quase sempre envolve **Role** + **Least Privilege**.
