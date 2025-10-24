# Sani — Navegador Windows (Offline + Web)

Este projeto cria um navegador simples para Windows (.NET WinForms) que pode navegar em páginas locais (offline) e também acessar a web (se houver conexão). Não usa Chromium — utiliza o controle WebBrowser (motor Trident / Internet Explorer) embutido no Windows para permitir um EXE mais leve.

Funcionalidades nesta versão:
- EXE Windows (.NET 6 / WinForms)
- Navegação online (http/https) e suporte offline via pasta pages/
- Botões: Voltar, Avançar, Início, Recarregar, Imagens (ON/OFF), Abrir arquivo, Imprimir, Buscar, Parar
- Favoritos (persistidos em favorites.json) — sem histórico
- Interface em português, com design inspirado no Netscape da imagem e com mais cores
- Publicação como EXE único via dotnet publish

Como rodar:
1. Instale .NET 6 SDK (ou .NET 7) no Windows.
2. No diretório do projeto:
   dotnet restore
   dotnet build
   dotnet run
3. Para publicar um EXE self-contained (Windows x64):
   dotnet publish -r win-x64 -c Release /p:PublishSingleFile=true --self-contained true

Estrutura:
- SaniOfflineBrowser.csproj
- Program.cs
- MainForm.cs
- MainForm.Designer.cs
- pages/home.html
- .gitignore

Observações:
- O motor WebBrowser usa o mecanismo do Internet Explorer e pode não renderizar sites modernos corretamente. Para renderização moderna offline seria necessário embutir CEF/WebView2/Gecko, que aumenta muito o tamanho do aplicativo.

Sinta-se à vontade para pedir melhorias (ex.: gerenciador de favoritos mais avançado, interface alternativa, empacotamento automático para instalação).