# 🚀 AWS Lambda .NET 10 com CloudFormation

## 🎯 Objetivo

Criar uma AWS Lambda em **.NET 10** usando:

- AWS CLI  
- CloudFormation  
- S3 para artefato  
- Deploy reproduzível  
- Invoke via CLI  

---

# 🧱 Pré-requisitos

## 1️⃣ AWS CLI configurado

```bash
aws --version
aws sts get-caller-identity
```

## 2️⃣ SDK .NET 10 instalado

```bash
dotnet --list-sdks
```

## 3️⃣ Instalar templates Lambda

```bash
dotnet new install Amazon.Lambda.Templates
```

## 4️⃣ Instalar ferramenta Lambda

```bash
dotnet tool install -g Amazon.Lambda.Tools
```

---

# 🟢 Passo 1 — Criar projeto Lambda

```bash
dotnet new lambda.EmptyFunction \
  -n MyFirstLambda \
  --framework net10.0

cd MyFirstLambda
```

Verifique o `.csproj`:

```xml
<TargetFramework>net10.0</TargetFramework>
```

---

# 🟢 Passo 2 — Código da função

Edite `Function.cs`:

```csharp
using Amazon.Lambda.Core;

[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

namespace MyFirstLambda;

public class Function
{
    public string FunctionHandler(string input, ILambdaContext context)
    {
        context.Logger.LogLine("Executando Lambda .NET 10");
        return $"Hello {input}";
    }
}
```

---

# 🟢 Passo 3 — Gerar pacote ZIP

```bash
dotnet lambda package
```

Artefato gerado:

```
bin/Release/net10.0/MyFirstLambda.zip
```

---

# 🟢 Passo 4 — Criar bucket S3 para artefatos

⚠️ O nome do bucket deve ser globalmente único.

```bash
aws s3 mb s3://lambda-artifacts-<ACCOUNT_ID>
```

---

# 🟢 Passo 5 — Upload do ZIP

```bash
aws s3 cp \
bin/Release/net10.0/MyFirstLambda.zip \
s3://ricardo-lambda-artifacts-<ACCOUNT_ID>/
```

---

# 🟢 Passo 6 — Template CloudFormation

Crie o arquivo `lambda-stack.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Lambda .NET 10 Stack

Resources:

  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

  MyLambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: MyFirstLambda
      Runtime: dotnet10
      Handler: MyFirstLambda::MyFirstLambda.Function::FunctionHandler
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        S3Bucket: lambda-artifacts-<ACCOUNT_ID>
        S3Key: MyFirstLambda.zip
      Timeout: 10
      MemorySize: 256
```

---

# 🟢 Passo 7 — Deploy da stack

Se existir stack anterior em erro:

```bash
aws cloudformation delete-stack --stack-name lambda-dotnet-stack
```

Deploy:

```bash
aws cloudformation deploy \
  --template-file lambda-stack.yaml \
  --stack-name lambda-dotnet-stack \
  --capabilities CAPABILITY_IAM
```

---

# 🟢 Passo 8 — Validar criação

```bash
aws lambda list-functions
```

---

# 🟢 Passo 9 — Invocar a Lambda

⚠️ AWS CLI v2 exige desativar base64 no payload:

```bash
aws lambda invoke \
  --function-name MyFirstLambda \
  --payload "\"Any text\"" \
  --cli-binary-format raw-in-base64-out \
  response.json
```

Ver resultado:

```bash
type response.json
```

Saída esperada:

```json
"Hello Any text"
```

---

# 🟢 Passo 10 — Ver logs no CloudWatch

```bash
aws logs describe-log-groups
```

---

# 🧨 Passo 11 — Destruir tudo

```bash
aws cloudformation delete-stack \
  --stack-name lambda-dotnet-stack
```

Isso remove:

- Lambda  
- IAM Role  
- Permissões  

(O bucket S3 permanece)

---

# 🧠 Arquitetura do fluxo

```
dotnet build
   ↓
ZIP
   ↓
S3 (artefato)
   ↓
CloudFormation
   ↓
Lambda
```

---

# 🏆 Boas práticas aplicadas

- Infraestrutura como código  
- Build separado da infra  
- Artefato versionável  
- Stack deletável  
- IAM gerenciado pela stack  
- Runtime .NET 10  

---

# 🔜 Próximos passos sugeridos

- Versionar artefatos no S3  
- Automatizar build + upload + deploy  
- Adicionar API Gateway  
- Integrar DynamoDB  
- Separar stacks por ambiente (dev/prod)  
