Ae pessoal essa classe simples para fazer um chatbot, a partir dela outras atividades podem ser feitas.

***
# TelegramChatbot simples.

## Para criar chatbot no telegram segue um breve tutorial
Primeiro você deve abrir seu telegram e procurar pelo @BotFather(vocês vão ver que a foto de perfil deixa o trocadilho mais obviu ainda),
Use o /new e ele vai questionar o nome de usuario e depois o nome do robo.
Após isso ele vai mandar uma msg com algumas informações importantes, o link curto para falar com seu chatbot.
O mais importante nessa mensagem é o Token HTTP gerado copie essas informações e salve.

## Explicação sobre a api de comunição utilizada no codigo
Primeiro de tudo essa api é oficial do telegram
Na classe chatbot tem uma variavel TOKEN e uma variavel URL (essa url é da API).
Preencha a variavel token com o seu token rode o programa e pode começar a conversar com ele
e ver o que acontece.

https://api.telegram.org/bot<seutoken>/getme
Retorna as informações do seu robo
{"ok":true,"result":{"id":"<id do robo>","is_bot":true,"first_name":"Nome","username":"Usuario"}}

https://api.telegram.org/bot<seutoken>/getupdates
{"ok":true,"result":[]}
Retorna as mensagens recebida pelo seu robo.

https://api.telegram.org/bot<seutoken>/sendMessage?text=Resposta do Robo&chat_id="<id da conversa>"
Passa as resposta do robo para o usuario.

## Recomendações
Debugar a aplicação para ver como ela se comporta.
Fazer alteração na classe que trata a mensagem.

## Importante
A classe dao.py está vazia, não quis deixar o código inicial complexo mas estejam livres para criar suas conexões de dados.
E para qualquer duvida pode entrar em contato comigo.


