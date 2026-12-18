# Usuários

Tela visível só para administradores, no menu **Administração**.

## Perfis

| Ação | Usuário | Administrador |
| --- | --- | --- |
| Usar todos os módulos | Sim | Sim |
| Trocar a própria senha e a própria chave do Gemini | Sim | Sim |
| Criar, editar, desativar e excluir usuários | Não | Sim |
| Redefinir a senha de outra pessoa | Não | Sim |

## Cadastrar alguém

1. Clique em **Novo usuário**.
2. Preencha nome, login, senha inicial e perfil.
3. Passe o login e a senha por um canal seguro e peça para a pessoa trocar a senha no primeiro acesso.

| Campo | Regra |
| --- | --- |
| Login | 3 a 50 caracteres: letras minúsculas, números, ponto, hífen ou sublinhado. Não pode repetir |
| Nome | 2 a 120 caracteres |
| Senha | No mínimo 8 caracteres |

## Quando alguém sai da equipe

Use **Desativar**. O acesso é cortado na hora, e a conta pode ser reativada depois. **Excluir** é definitivo.

O administrador não pode desativar, excluir nem rebaixar a própria conta, para que sempre exista um administrador ativo. Se o acesso de administrador for perdido, veja [como recuperar](https://github.com/MarieleV/Notificacao-CAJ/wiki/Instalacao#recuperar-o-acesso-de-administrador).

A lista de funcionários das buscas de Redigir Notificação e da Ouvidoria é outra coisa: ela fica no código do back-end, em `src/data/funcionarios.js`.
