<p align="center"><img src="grimorio-icone.png" width="140" alt="Grimório de Leituras"></p>

# Grimório de Leituras

Um diário de leituras encantado: estante com lombadas, calendário de leitura, metas do ano, citações favoritas, notas, sagas e estatísticas. Tudo em português, pensado para usar no celular.

Criado por **Lauriany Esther**.

---

## Como ter o seu

O Grimório funciona como um **artefato do Claude**. Você publica a sua própria cópia na sua conta do Claude e ela é só sua: seus livros ficam guardados na sua conta, e ninguém mais vê.

1. Baixe o arquivo [`index.html`](index.html). Clique nele e depois no botão de download (↓).
2. Abra uma conversa nova no [Claude](https://claude.ai), anexe o arquivo e cole a mensagem abaixo:

```
Publique este arquivo index.html como um artefato meu, sem mudar nada no código, com o título "Grimório de Leituras".
Ative estes recursos no artefato:
- db (banco de dados) com a regra [{"path":"","read":"admin","write":"owner"}], para que só eu leia e grave os meus dados
- user
- assets (para guardar as capas)
- sample com imagens ligadas (images: true), para importar livros por print
Depois me mande o link.
```

   O Claude pode perguntar se você quer mesmo ativar esses recursos, porque o código veio de outra pessoa. É só confirmar.
3. Abra o link. Na primeira vez, o Grimório pergunta como você quer ser chamada.

> Para usar o banco de dados e a importação com IA, a sua conta do Claude precisa aceitar artefatos com esses recursos. Se o Claude disser que não consegue ativar algum deles, o app ainda funciona, mas salva só no navegador daquele aparelho.

## Como colocar os seus livros

Dentro do app, toque em **＋ Livro → Importar** e mande:

- **prints** da sua estante no Kindle, Skeelo, Goodreads ou outro app;
- uma **lista com os nomes** dos livros, copiada de onde for;
- um **relatório** que você tiver, como o histórico da Amazon ou uma planilha.

O Claude lê, monta a lista com autor, páginas, gênero e saga, e você só confere antes de salvar.

## Atualizações

Quando sair uma versão nova aqui, baixe o `index.html` de novo e peça ao Claude para publicar **no mesmo artefato** (mande o link dele). Seus livros continuam lá.

## Tem uma ideia? 💡

Pensou em algo que deixaria o Grimório ainda mais legal? Me conta! As melhores sugestões podem entrar numa próxima versão, para todo mundo.

👉 [Mandar uma sugestão](https://github.com/LaurianyEsther/grimorio-de-leituras/issues/new?title=Sugest%C3%A3o%3A%20&body=O%20que%20eu%20gostaria%20que%20o%20Grim%C3%B3rio%20tivesse%3A%0A%0APor%20que%20seria%20legal%3A%0A)

É preciso ter uma conta gratuita no GitHub. Se encontrar algum erro, pode avisar pelo mesmo link.

## Licença

© 2026 Lauriany Esther. Todos os direitos reservados.

**Uso pessoal.** Você pode instalar uma cópia na sua conta do Claude e usar à vontade. Para indicar o Grimório a alguém, compartilhe o link deste repositório, não o arquivo. Não é permitido redistribuir, republicar, divulgar versões modificadas, vender ou remover o crédito. Os detalhes estão em [LICENSE](LICENSE).
