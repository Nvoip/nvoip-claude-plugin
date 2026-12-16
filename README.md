# Nvoip para Claude

Este plugin conecta o Claude ao MCP Server oficial da Nvoip e acrescenta skills para orientar jornadas comuns de telefonia e atendimento. Ele ajuda a diagnosticar falhas em ligações, preparar relatórios mensais, instalar o widget do site e iniciar o uso da plataforma.

O acesso usa OAuth e respeita a conta, o plano, o perfil e as permissões configuradas no Painel Nvoip. As skills não contêm credenciais e não ampliam as permissões do usuário. Alterações operacionais continuam sujeitas às confirmações e políticas expostas pelo servidor MCP.

Compras, renovações, assinaturas e débitos não são executados pelo plugin publicado no diretório. Quando aplicável, o assistente apenas orienta o usuário ou fornece um link para conferência no Painel Nvoip.

## O que as ferramentas do servidor podem fazer na sua conta

A maior parte das ferramentas só consulta: relatórios de ligações e atendimentos, chamados, agenda, fluxos, widget, integrações, base de conhecimento e dados financeiros da própria conta.

Algumas ferramentas **enviam, publicam, alteram ou apagam** coisas na conta. Elas só funcionam se, ao conectar, você autorizar alterações e se o seu usuário tiver permissão de escrita no Painel. Todas vêm marcadas como ferramentas que alteram a conta, e o Claude pede sua aprovação antes de usar cada uma, a não ser que você a tenha liberado para sempre.

- **Com prévia no servidor:** agenda, chamados, fluxos e automações de fluxo, widget, integrações, base de conhecimento, CRM e convites, e as ações da equipe da Nvoip. O servidor mostra antes o que vai mudar e só executa depois da sua confirmação.
- **Sem prévia no servidor:** as ações nas conversas com clientes e a ligação. Elas executam assim que você aprova o uso da ferramenta no Claude.

O que cada grupo faz:

- **Enviar mensagens aos seus clientes:** responder conversas de WhatsApp, Chat e redes sociais, além de assumir, transferir, etiquetar e encerrar essas conversas. A mensagem sai assim que você aprova.
- **Agenda:** marcar, remarcar e cancelar compromissos. O cliente agendado pode receber convite ou aviso por e-mail.
- **Chamados com a Nvoip:** abrir um chamado com o suporte e responder chamados já abertos.
- **Publicar:** publicar fluxos de URA e chatbot, que passam a atender ligações e conversas, e publicar o widget do site, que passa a aparecer para os visitantes. Também salvar, duplicar, validar e testar rascunhos de fluxo, salvar rascunhos do widget e, em contas do piloto, aplicar mudanças nas automações de um fluxo.
- **Apagar e desativar:** ao publicar o widget, os itens marcados para exclusão no rascunho são apagados. Também é possível arquivar uma base de conhecimento e desativar fontes dela.
- **Integrações e base de conhecimento:** criar e editar integrações HTTP da conta, incluindo a credencial guardada; criar e editar bases de conhecimento; adicionar e reindexar fontes, como sites e documentos.
- **CRM e acesso de pessoas:** em contas do piloto do CRM, configurar o funil de vendas e criar usuários, com convite por e-mail.
- **Só para a equipe interna da Nvoip:** fazer uma ligação que toca primeiro no ramal de quem está conectado e executar ações aprovadas em chamados e jornadas de clientes, como mudar status, trocar o responsável ou responder por e-mail. Contas de clientes não veem essas ferramentas.

Nenhuma ferramenta paga, compra ou debita saldo pelo plugin do diretório. A transcrição paga de gravações fica bloqueada para os clientes do diretório.

Nos relatórios por pessoa, cada atendente aparece pela sigla e, quando houver, pelo ramal (por exemplo, "LC · 10703055"), nunca pelo nome completo.

## Componentes

- Conector remoto: `https://mcp.nvoip.com.br/mcp`
- Skill de diagnóstico de falhas em ligações
- Skill de relatório mensal de atendimento
- Skill de instalação do widget Nvoip
- Skill de primeiros passos na Nvoip

## Suporte e privacidade

- [Central de Ajuda](https://suporte.nvoip.com.br/portal/pt/kb/articles/como-configurar-o-mcp-server-da-nvoip)
- [Política de Privacidade](https://www.nvoip.com.br/politica-de-privacidade/)
- [Termos de Uso](https://www.nvoip.com.br/documentos/termo-de-uso.pdf)
