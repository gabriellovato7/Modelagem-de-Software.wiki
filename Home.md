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


## UC-02 Cadastrar Eleitor

## Ator: API de cadastro

### Fluxo principal

* API envia dados do eleitor.

* Valida unicidade dos dados.

*Sistema cadastra eleitor.

* Permite que UC-01 (Votar) seja executado.

### Fluxos secundários

* Rejeita CPF já Cadastrado.

* Nega cadastro caso haja dados inválidos ou incompletos.

## UC-03 Cadastrar Candidato

## Ator: API de cadastro

### Fluxo principal

* API envia dados do candidato.

* Sistema valida consistência com cargo e número.

* Sistema cadastra candidato.

### Fluxos secundários

* Rejeita caso o número de candidato já esta em uso.

* Rejeita caso candidato já esteja cadastrado em um cargo.

## UC-04 Cadastrar a UEV para uma UEG

## Ator: Administrador

### Fluxo principal

* Administrador seleciona UEG.

* Cadastra a UEV correspondente.

* Permite envio de votos (UC-02).

### Fluxos secundários

* UEV já cadastrada na mesma ou em outra EUG, erro no cadastro.

## UC-05 Finalizar Eleição

## Ator: Administrador

### Fluxo principal

* Administrador acessa painel de gerenciamento.

* Cria/edita/exclui eleições.

### Fluxos secundários

* Validações de datas e duplicidade de eleições.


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

# Diagrama de Estados

* UEg

<img width="1616" height="532" alt="image" src="https://github.com/user-attachments/assets/c3b4fb9a-a87e-4836-9bf9-9d5153fc00bb" />

* UEv

<img width="1924" height="478" alt="image" src="https://github.com/user-attachments/assets/cb1e0ee8-10da-473b-8ace-57e307f86901" />

* Eleição

<img width="1552" height="340" alt="image" src="https://github.com/user-attachments/assets/6316ce2b-2a9f-4169-8238-5d0bb509ed1b" />

* Eleitor

<img width="1366" height="614" alt="image" src="https://github.com/user-attachments/assets/c09fe4c9-51bd-4455-97a6-4293359dee00" />

* Voto

<img width="1174" height="638" alt="image" src="https://github.com/user-attachments/assets/d0d4789a-6b4f-4ded-b73b-f323a666ff0d" />


* Cargo

<img width="962" height="540" alt="image" src="https://github.com/user-attachments/assets/3b705d93-86e2-4a63-b362-786c957d016e" />

* Candidato

<img width="762" height="286" alt="image" src="https://github.com/user-attachments/assets/cbfc3df3-571d-4d0a-a6ab-b7146a3fb2dd" />

# Diagrama de atividades

* Votar

<img width="662" height="1136" alt="image" src="https://github.com/user-attachments/assets/a0d5b18a-0bf5-4ffc-910f-aa97fb9fae04" />

* Cadastrar eleitor

<img width="584" height="1042" alt="image" src="https://github.com/user-attachments/assets/a1f3b3e1-0a6a-4f9f-b331-ae13d9ed02a4" />

* Cadastrar candidato

<img width="1237" height="1111" alt="image" src="https://github.com/user-attachments/assets/d824630c-903f-49d9-aafb-6698762b58c7" />

* Cadastrar UEV para UEG

<img width="505" height="547" alt="image" src="https://github.com/user-attachments/assets/941767d6-fbcd-4f74-a4c0-2efd3ae6dbc4" />

* Finalizar Eleição

<img width="480" height="596" alt="image" src="https://github.com/user-attachments/assets/6251218d-24ed-4328-81a1-f60e683bdd63" />

# Diagrama de Componentes

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/68b6ea3d-012d-4d15-bf18-a20bb3844026" />

