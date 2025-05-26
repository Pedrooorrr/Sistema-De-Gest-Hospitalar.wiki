# Prontuário Eletrônico
Acesso não autorizado a prontuários

* Probabilidade: Alta 
* Impacto: Alto
* Nível: Crítico 
* Ação preventiva: Implementar 2FA e controle de permissões
* Plano de contingência: Bloqueio imediato + auditoria

Perda de dados do paciente

* Probabilidade: Média
* Impacto: Alto
* Nível: Alto
* Ação preventiva:  Backup diário e replicação em nuvem segura
* Plano de contingência:  Recuperação de backup

# Agendamento
Conflito de horários (overbooking) 

* Probabilidade: Alta
* Impacto: Médio
* Nível: Alto
* Ação preventiva: Validação em tempo real
* Plano de contingência: Alertar recepção e sugerir alternativas

# Medicamentos
Administração errada (ex: remédio não prescrito) 

* Probabilidade: Média
* Impacto: Crítico
* Nível: Crítico
* Ação preventiva: Validação cruzada com prescrição médica
* Plano de contingência: Bloqueio e alerta para médico

# Segurança LGPD
Vazamento de dados sensíveis

* Probabilidade: Baixa
* Impacto: Crítico
* Nível: Alto
* Ação preventiva: Criptografia ponta-a-ponta + auditorias
* Plano de contingência: Notificação à ANPD, contenção e retrabalho

# Sistema
Falha no envio de SMS/email (notificação de consulta)

* Probabilidade: Média
* Impacto: Baixo
* Nível: Médio
* Ação preventiva: Verificação de gateway de envio
* Plano de contingência: Tentativa de novo envio + fallback por email

Lentidão ou instabilidade na busca por prontuário

* Probabilidade: Média
* Impacto: Médio
* Nível: Médio
* Ação preventiva: Otimizar consultas e indexar banco
* Plano de contingência: Usar cache e logs assíncronos

# Equipe
Treinamento inadequado dos usuários

* Probabilidade: Alta
* Impacto: Médio
* Nível: Alto
* Ação preventiva: Treinamento obrigatório e manual de uso
* Plano de contingência: Suporte técnico imediato

Falta de comprometimento com prazos 

* Probabilidade: Alta
* Impacto: Alto
* Nível: Crítico
* Ação preventiva: Reuniões periódicas e cronograma detalhado
* Plano de contingência: Reavaliação de tarefas e redistribuição

Comunicação falha entre setores

* Probabilidade: Média
* Impacto: Alto
* Nível: Alto
* Ação preventiva: Implementar canais de comunicação integrados
* Plano de contingência: Workshops de alinhamento e reuniões diárias

Resistência à adoção do sistema

* Probabilidade: Média
* Impacto: Médio
* Nível: Alto
* Ação preventiva: Campanhas internas de conscientização
* Plano de contingência: Suporte personalizado e escuta ativa

