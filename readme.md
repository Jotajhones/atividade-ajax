# Atividade AJAX - CEP

## Faculdade de Tecnologia e Inovação SENAC
**Professor:** Marcio Araya  
**Aluno:** João Pedro Silva de Lima

---

Este repositório contém as implementações de consumo da API ViaCEP utilizando diferentes abordagens de assincronismo em JavaScript: `fetch`, `Promises` (com XMLHttpRequest) e `async/await`.

## Pesquisa e Comparação de Métodos

### 1. XMLHttpRequest (XHR)
Foi a primeira forma padronizada de fazer requisições assíncronas no navegador (o coração do AJAX tradicional). 
- **Vantagens:** Amplo suporte (funciona em navegadores muito antigos) e permite acompanhar o progresso de upload/download nativamente.
- **Desvantagens:** Sintaxe muito verbosa, baseada em eventos e callbacks.).

### 2. Promises
Uma Promise é um objeto que representa a eventual conclusão (ou falha) de uma operação assíncrona. Em vez de passar callbacks para uma função, você encadeia métodos `.then()` e `.catch()`.
- **Vantagens:** Resolve o problema do Callback Hell, tornando o fluxo de dados mais linear e facilitando o tratamento de erros.
- **Desvantagens:** Ainda requer encadeamento de blocos `.then()`, o que pode ficar complexo se houver muitas requisições dependentes umas das outras.

### 3. Fetch API
É a interface moderna nativa do navegador para realizar requisições HTTP, substituindo o XMLHttpRequest. O `fetch` já retorna uma Promise por padrão.
- **Vantagens:** Sintaxe muito mais limpa e moderna. Integrado nativamente com Promises.
- **Desvantagens:** Não rejeita a Promise em erros HTTP (como 404 ou 500), apenas em falhas de rede. É necessário tratar o status da resposta manualmente.

### 4. Async/Await
Introduzido no ES8 (ES2017). Permite escrever código assíncrono que se parece muito com código síncrono.
- **Vantagens:** A sintaxe mais legível e limpa de todas. Facilita muito a manutenção do código e o tratamento de erros (usando `try/catch` tradicional).
- **Desvantagens:** Pode bloquear a execução de outras operações assíncronas independentes se não for usado corretamente (ex: esquecer de usar `Promise.all` quando necessário).

## Comparação de Desempenho e Facilidade de Uso

- **Desempenho:** Em termos de tempo de execução no navegador, a diferença de performance entre `XMLHttpRequest`, `fetch` e `async/await` é praticamente nula (microsegundos). Por baixo dos panos, a engine do JavaScript gerencia as Web APIs de forma semelhante na fila de microtasks.
- **Facilidade de Uso (Do melhor para o pior):**   
  1. **Async/Await:** Abordagem mais fácil de escrever, ler e dar manutenção, porém pode ser complexas com multiplas requisições, pessoalmente para projetos maiores prefiro o fetch.
  2. **Fetch com .then():** Muito prático e direto, ideal para requisições simples.
  3. **Promises (XHR encapsulado):** Trabalhoso para escrever do zero.
  4. **XMLHttpRequest:** Extremamente verboso e obsoleto para novos projetos sem o uso de bibliotecas de abstração.
