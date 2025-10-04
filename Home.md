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


# Diagrama de Sequencia

* UC-01 Votar
<img width="665" height="745" alt="image" src="https://github.com/user-attachments/assets/9a7f2ea4-ac2b-444d-a9ff-c7807df428bf" />

* UC-02 Cadastrar Eleitor
<img width="594" height="505" alt="image" src="https://github.com/user-attachments/assets/d9eb75c5-ef90-484e-a3c9-a3dd3a5314dd" />

* UC-03 Cadastrar Candidato
<img width="649" height="554" alt="image" src="https://github.com/user-attachments/assets/63a0787d-875e-446b-a546-9c9fa3b1bdd8" />

* UC-04 Cadastrar UEV para uma UEG
<img width="464" height="549" alt="image" src="https://github.com/user-attachments/assets/47f54e0a-ec6e-438b-916f-479395e63506" />

* UC-05 Finalizar Eleição
<img width="625" height="547" alt="image" src="https://github.com/user-attachments/assets/81a36a57-ab79-4577-a2b1-bdc9b7bfc647" />
