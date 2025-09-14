Welcome to the Modelagem-de-Software wiki!

# Diagrama de casos de uso
![casos de uso](https://github.com/user-attachments/assets/fe49e3df-cc78-4914-9151-f0f527c7cd3f)

## UC-01 Votar

## Ator: Eleitor

### Fluxo principal:

* Eleitor acessa o sistema.

* Eleitor seleciona candidatos.

* Sistema exibe lista dos candidatos escolhidos (UC-03).

* Voto é enviado para a UEV (UC-02).

### Fluxos secundários:

* Se o eleitor não estiver cadastrado, inclui UC-04 (Cadastrar o eleitor).

* Validação de elegibilidade ou erros no sistema de votação.

## UC-02 Enviar voto para UEV

## Ator: Eleitor

### Fluxo Principal

* Recebe o voto do UC-01.

* UEV valida e registra voto.

* Envia voto para a UEV correspondente.

### Fluxos secundários

* Caso a UEV não esteja cadastrada, inclui UC-06 (Cadastrar UEV para UEG).

## UC-03 Exibir informações dos candidatos

## Ator: Urna

### Fluxo Principal

* Usuário solicita lista de candidatos.

* Sistema exibe informações dos candidatos.

### Fluxos secundários

* Caso não existam candidatos cadastrados e/ou não tenha candidato correspondente ao número digitado, exibe mensagem de aviso.

## UC-04 Cadastrar Eleitor

## Ator: API de cadastro

### Fluxo principal

* API envia dados do eleitor.

* Valida unicidade dos dados.

*Sistema cadastra eleitor.

* Permite que UC-01 (Votar) seja executado.

### Fluxos secundários

* Rejeita CPF já Cadastrado.

* Nega cadastro caso haja dados inválidos ou incompletos.

## UC-05 Cadastrar Candidato

## Ator: API de cadastro

### Fluxo principal

* API envia dados do candidato.

* Sistema valida consistência com cargo e número.

* Sistema cadastra candidato.

### Fluxos secundários

* Rejeita caso o número de candidato já esta em uso.

* Rejeita caso candidato já esteja cadastrado em um cargo.

## UC-06 Cadastrar a UEV para uma UEG

## Ator: Administrador

### Fluxo principal

* Administrador seleciona UEG.

* Cadastra a UEV correspondente.

* Permite envio de votos (UC-02).

### Fluxos secundários

* UEV já cadastrada na mesma ou em outra EUG, erro no cadastro.

## UC-07 Gerenciar as eleições

## Ator: Administrador

### Fluxo principal

* Administrador acessa painel de gerenciamento.

* Cria/edita/exclui eleições.

### Fluxos secundários

* Validações de datas e duplicidade de eleições.

## UC-08 Consultar votos por UEV e UEG

## Ator: Administrador

### Fluxo principal

* Administrador seleciona UEV ou UEG.

* Sistema exibe votos consolidados.

### Fluxos secundários

* Caso não existam votos ou tenham inconsistências, exibe aviso.
* UEv ainda não transmitiu votos, relatório incompleto



# Diagrama de classes
<img width="1285" height="955" alt="image" src="https://github.com/user-attachments/assets/4d89d8d9-bef3-4ebb-a690-b0ddf3951771" />