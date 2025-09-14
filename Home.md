Welcome to the Modelagem-de-Software wiki!

# Diagrama de casos de uso
![casos de uso](https://github.com/user-attachments/assets/fe49e3df-cc78-4914-9151-f0f527c7cd3f)

## UC-01

## Ator: Eleitor

### Fluxo principal:

* Eleitor acessa o sistema.

* Seleciona candidatos.

* Inclui envio do voto para a UEv (UC-02).

### Fluxos secundários:

* Se o eleitor não estiver cadastrado, inclui UC-04 (Cadastrar o eleitor).

* Validação de elegibilidade ou erros no sistema de votação.

## UC-02

## Ator: Eleitor

### Fluxo Principal

* Recebe o voto do UC-01.

* Envia voto para a UEv correspondente.

### Fluxos secundários

* Caso a UEv não esteja cadastrada, inclui UC-06 (Cadastrar UEv para UEG).

## UC-03

## Ator: Urna

### Fluxo Principal

* Usuário solicita lista de candidatos.

* Sistema exibe informações dos candidatos.


### Fluxos secundários

* Caso não existam candidatos cadastrados e/ou não tenha candidato correspondente ao número digitado, exibe mensagem de aviso.

## UC-04

## Ator: API de cadastro

### Fluxo principal

* API envia dados do eleitor.

* Sistema cadastra eleitor.

* Permite que UC-01 (Votar) seja executado.

### Fluxos secundários

* Rejeita CPF já Cadastrado.

* Nega cadastro caso haja dados inválidos ou incompletos.

## UC-05

## Ator: API de cadastro

### Fluxo principal

* API envia dados do candidato.

* Sistema cadastra candidato.

### Fluxos secundários

* Rejeita caso o número de candidato já esta em uso.

## UC-06

## Ator: Administrador

### Fluxo principal

* Administrador seleciona UEG.

* Cadastra a UEv correspondente.

* Permite envio de votos (UC-02).

### Fluxos secundários

* UEv já cadastrada na mesma ou em outra EUg, erro no cadastro.

## UC-07

## Ator: Administrador

### Fluxo principal

* Administrador acessa painel de gerenciamento.

* Cria/edita/exclui eleições.

### Fluxos secundários

* Validações de datas e duplicidade de eleições.

## UC-08

## Ator: Administrador

### Fluxo principal

* Administrador seleciona UEv ou UEG.

* Sistema exibe votos consolidados.

### Fluxos secundários

* Caso não existam votos ou tenham inconsistências, exibe aviso.
* UEv ainda não transmitiu votos, relatório incompleto



# Diagrama de classes
<img width="1285" height="955" alt="image" src="https://github.com/user-attachments/assets/4d89d8d9-bef3-4ebb-a690-b0ddf3951771" />