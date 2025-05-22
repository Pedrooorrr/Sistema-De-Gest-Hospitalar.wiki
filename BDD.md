# Behavior-Driven Development


## 1. Prontuário Eletrônico do Paciente
**Sendo:** Médico sendo responsável por realizar os prontuários com seus pacientes.

**Posso:** Acessar e atualizar o prontuário eletrônico do paciente.

**Para:** Possa registrar diagnósticos, prescrições e histórico de atendimentos de forma segura e eficiente.

### Cenários BDD (Prontuário Eletrônico)
**Cenário 1: Acesso ao prontuário por médico autorizado**
* Dado que um médico está logado no sistema com credenciais válidas;
* E possui permissão para acessar o prontuário do paciente;
* Quando ele busca pelo paciente pelo nome ou ID;
* Então o sistema exibe o prontuário completo;
* E registra no log de acesso a consulta.

**Cenário 2: Tentativa de acesso não autorizado**
* Dado que um funcionário não autorizado tenta acessar um prontuário;
* Quando ele insere o ID do paciente;
* Então o sistema exibe uma mensagem de "Acesso negado";
* E registra a tentativa de acesso indevido.


## 2. Agendamento de Consultas
**Sendo:** Recepcionista.

**Posso:** Agendar, remarcar e cancelar consultas.

**Para:** Os pacientes tenham horários organizados e os médicos saibam sua agenda diária.

### Cenários BDD (Agendamento)
**Cenário 1: Agendamento de consulta com sucesso;**
* Dado que a recepcionista seleciona um médico disponível;
* E verifica os horários livres;
* Quando ela insere os dados do paciente e confirma;
* Então o sistema registra a consulta na agenda do médico;
* E envia um SMS/e-mail de confirmação para o paciente.

**Cenário 2: Tentativa de agendamento em horário indisponível**
* Dado que a recepcionista tenta marcar uma consulta;
* Quando o horário já está ocupado;
* Então o sistema exibe uma mensagem de "Horário indisponível";
* E sugere alternativas próximas.


## 3. Controle de Medicamentos
**Sendo:** Enfermeiro.

**Posso:** Registrar a administração de medicamentos.

**Para:** O histórico de medicação do paciente seja preciso e evite erros.

### Cenários BDD (Medicamentos)
**Cenário 1: Registro de medicação administrada**
* Dado que o enfermeiro acessa o prontuário do paciente;
* E seleciona o medicamento prescrito;
* Quando ele registra a dose e horário de administração;
* Então o sistema atualiza o histórico do paciente;
* E gera um alerta se houver interação medicamentosa.

**Cenário 2: Tentativa de administrar medicamento não prescrito**
* Dado que o enfermeiro tenta registrar um remédio não autorizado;
* Quando ele seleciona um medicamento fora da prescrição;
* Então o sistema bloqueia a ação;
* E solicita confirmação do médico.


## 4. Segurança e Privacidade de Dados
**Sendo:** Administrador do Sistema
**Posso:** Garantir que apenas usuários autorizados acessem informações sensíveis
**Para:** O hospital esteja em conformidade com a LGPD.
### Cenários BDD (Segurança)
**Cenário 1: Autenticação com dois fatores (2FA)**
* Dado que um médico tenta acessar o sistema;
* Quando ele insere login e senha corretos;
* Então o sistema envia um código de verificação por SMS/e-mail;
* E só libera o acesso após a confirmação.

**Cenário 2: Criptografia de dados sensíveis**
* Dado que um prontuário é salvo no banco de dados;
* Quando um invasor tenta acessar os dados brutos;
* Então as informações aparecem criptografadas;
* E só podem ser lidas com a chave de descriptografia.



