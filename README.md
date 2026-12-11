# FROIS TECH LAB

Plataforma educacional familiar com 40 aulas e cinco projetos. Frontend estático publicado na Vercel, autenticação e persistência via Supabase. O acesso é restrito a usuários autorizados por políticas de banco de dados e depende do consentimento do responsável para cada aluno.

## Implantação

- A branch `main` contém o aplicativo e recursos visuais e sonoros.
- O frontend usa exclusivamente uma chave pública publishable; nunca adicionar chaves secretas, senhas, e-mails familiares ou registros de alunos ao repositório.
- Os perfis e as autorizações são administrados no banco e no painel de responsáveis.
- A primeira ativação requer a criação de usuários confirmados no Supabase Auth pelo responsável. Não existe PIN de demonstração nesta versão.
- A gravação de progresso usa controle de revisão; um conflito entre dispositivos não sobrescreve automaticamente o registro mais recente.

## Validação

Deploy e verificações estáticas concluídos. O teste real de autenticação, consentimento e sincronização entre aparelhos depende da ativação das contas. O histórico da demonstração local não foi migrado automaticamente.
