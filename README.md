# CloudFormation-e-Stacks
# 📦 Infraestrutura como Código com AWS CloudFormation

Este documento apresenta um guia prático para criação de stacks com o AWS CloudFormation, seus principais usos, comparação com Terraform e os modelos de IaC mais utilizados.

---

## 🚀 Passo a Passo: Criando Stacks com CloudFormation

1. **Defina o Template**
   - Escreva um arquivo YAML ou JSON que descreva os recursos da AWS (EC2, S3, RDS, etc).
   - Exemplo de estrutura:
     ```yaml
     Resources:
       MyBucket:
         Type: AWS::S3::Bucket
         Properties:
           BucketName: meu-bucket-exemplo
     ```

2. **Valide o Template**
   - Use o comando:
     ```bash
     aws cloudformation validate-template --template-body file://template.yaml
     ```

3. **Crie a Stack**
   - Execute:
     ```bash
     aws cloudformation create-stack \
       --stack-name MinhaStack \
       --template-body file://template.yaml \
       --parameters ParameterKey=Nome,ParameterValue=Valor
     ```

4. **Monitore o Status**
   - Verifique o progresso:
     ```bash
     aws cloudformation describe-stacks --stack-name MinhaStack
     ```

5. **Atualize a Stack**
   - Modifique o template e aplique:
     ```bash
     aws cloudformation update-stack \
       --stack-name MinhaStack \
       --template-body file://template-atualizado.yaml
     ```

6. **Delete a Stack**
   - Para remover todos os recursos:
     ```bash
     aws cloudformation delete-stack --stack-name MinhaStack
     ```

---

## 🛠️ Usos Comuns do CloudFormation

- Provisionamento automatizado de infraestrutura
- Gerenciamento de ambientes multi-região
- Controle de versões de infraestrutura
- Integração com CI/CD
- Auditoria e conformidade via Stack Drift Detection

---

## ⚔️ CloudFormation vs Terraform

| Característica         | CloudFormation                          | Terraform                              |
|------------------------|------------------------------------------|----------------------------------------|
| Linguagem              | YAML/JSON                                | HCL (HashiCorp Configuration Language) |
| Multi-cloud            | ❌ Somente AWS                           | ✅ Suporta AWS, Azure, GCP, etc.       |
| Estado                 | Gerenciado pela AWS                      | Arquivo local ou remoto (backend)      |
| Modularidade           | Limitada (com nested stacks)             | Alta (com módulos reutilizáveis)       |
| Curva de aprendizado   | Menor para quem já usa AWS               | Maior, mas mais flexível               |
| Ferramentas de terceiros | Integração nativa com AWS               | Ecossistema amplo de plugins           |

---

## 🧩 Modelos de IaC (Infraestrutura como Código)

- **Declarativo**: Define o estado desejado (ex: CloudFormation, Terraform)
- **Imperativo**: Define comandos passo a passo (ex: Ansible, Chef)
- **Híbrido**: Combina ambos os estilos (ex: Pulumi com TypeScript/Python)

---

## 📚 Recursos Adicionais

- [Documentação oficial do CloudFormation](https://docs.aws.amazon.com/cloudformation/)
- [Guia de boas práticas IaC da AWS](https://aws.amazon.com/architecture/)
- [Terraform Registry](https://registry.terraform.io/)

---

> 💡 Dica: Use o AWS CloudFormation Designer para visualizar e editar templates de forma gráfica.

