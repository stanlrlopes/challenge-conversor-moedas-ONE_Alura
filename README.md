# Conversor de Moedas - Challenge Back End ONE

## 📌 Sobre o Projeto
O **Conversor de Moedas** é uma aplicação em **Java 21** desenvolvida no contexto do Challenge Back End da formação **Oracle Next Education (ONE/Alura)**.  
O sistema permite ao usuário realizar conversões de moedas em tempo real por meio de um **menu no console**, utilizando a **Exchange Rate API** como fonte dos valores de câmbio.

Além da conversão, o sistema mantém um **histórico das conversões realizadas** e exibe **logs de execução**, fornecendo ao usuário uma experiência mais completa e confiável.

---

## 🎯 Objetivos
- Permitir conversão de valores entre diferentes moedas de forma simples e interativa (via console).
- Utilizar dados **atualizados em tempo real** a partir da API pública **Exchange Rate API**.
- Registrar um **histórico de conversões** durante a execução da aplicação.
- Demonstrar aplicação de **boas práticas em Java**, consumo de APIs externas e uso de bibliotecas externas como o Gson.

---

## 🛠️ Tecnologias e Dependências
- **Java JDK 21**
- **Gson** (para manipulação de JSON)
- **HttpClient** (nativo do Java para chamadas HTTP)
- **IDE**: IntelliJ IDEA (ou qualquer IDE de sua preferência)
- **API**: [Exchange Rate API](https://www.exchangerate-api.com/)

---

## ⚙️ Instalação e Pré-requisitos

Antes de rodar o projeto, verifique se você possui:

1. **Java JDK 21** instalado e configurado no PATH  
   ```bash
   java -version
   ```
   Deve exibir algo como:  
   `openjdk version "21"`

2. **Dependência Gson** adicionada:  
   Caso use **Maven**, inclua no `pom.xml`:
   ```xml
   <dependency>
       <groupId>com.google.code.gson</groupId>
       <artifactId>gson</artifactId>
       <version>2.11.0</version>
   </dependency>
   ```
   Caso contrário, baixe o `.jar` no site do Gson e adicione ao classpath.

3. **Variável de Ambiente da API**  
   Configure a variável `API_KEY_EXCHANGE_RATE` no seu sistema com a chave obtida no site da Exchange Rate API.

   🔹 Windows (PowerShell):
   ```powershell
   setx API_KEY_EXCHANGE_RATE "sua_chave_aqui"
   ```

   🔹 Linux / Mac (bash/zsh):
   ```bash
   export API_KEY_EXCHANGE_RATE="sua_chave_aqui"
   ```

   🔹 IntelliJ IDEA (Run Configurations):
   - Vá em **Run → Edit Configurations**
   - Em **Environment Variables**, adicione:
     ```
     API_KEY_EXCHANGE_RATE=sua_chave_aqui
     ```

---

## ▶️ Como Executar o Projeto Localmente

1. **Clone ou extraia** o projeto no seu computador.  
2. Abra o projeto no **IntelliJ IDEA** (ou em outra IDE de sua preferência).  
3. Certifique-se de que o **SDK** configurado seja o **Java 21**.  
4. Configure a variável de ambiente `API_KEY_EXCHANGE_RATE` conforme explicado acima.  
5. Compile e execute a classe principal (provavelmente chamada `Main`).  
6. O menu será exibido no console, permitindo:
   - Selecionar moedas de origem e destino
   - Informar o valor a ser convertido
   - Ver o resultado em tempo real
   - Consultar o histórico das conversões feitas

Exemplo de uso no console:
```
=== Conversor de Moedas ===
1 - Converter moeda
2 - Ver histórico de conversões
3 - Sair
Escolha uma opção:
```

---

## 📚 Funcionalidades Extras
- Histórico das conversões realizadas durante a execução.
- Logs no console para acompanhar requisições e resultados.

---

## 👨‍💻 Autor
**Stanlr Lopes**  
Projeto desenvolvido como parte do Challenge Back End da formação **Oracle Next Education (ONE/Alura)**.
