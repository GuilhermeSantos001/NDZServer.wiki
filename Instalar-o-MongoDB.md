# Baixar
> Você precisa acessar a [Central de Downloads](https://www.mongodb.com/download-center) do mongoDB, em **Community Server** baixe a versão para seu sistema operacional

# Instalar
> Depois de baixar o arquivo **.MSI**, execute e instale, você pode instalar a versão **complete** ou **custom**, a diferença é que a **complete** instala o mongoDB no **"C:"** e a **custom** permite alterar o local de instalação e mudar umas opções, eu gosto de instalar a **complete**. Instale o **MongoDB Compass Community** para acessar o mongoDB fora do **CMD**

# Configurar
> Agora que o mongoDB foi instalado vamos configurar tudo. Acesse a pasta do mongoDB, se você instalou a versão complete então é esse o caminho(**C:\Program Files\MongoDB**), crie a pasta(**data**) e dentro desta pasta crie as pastas(**db** e **log**). Agora vamos criar o arquivo **mongod.cfg**, acesse a pasta **Server**, crie o arquivo, baixe([mongod.cfg](https://pastebin.com/raw/Zny1seGP)), mude os valores que desejar. Abra o **CMD** e execute a linha de comando(**"C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe" --config "C:\Program Files\MongoDB\Server\3.6\mongod.cfg" --install**, se você não instalou a versão complete troque o caminho do mongoDB) agora vamos criar 3 arquivos para inicializar, desligar e verificar se o serviço do mongoDB está ligado, baixe aqui os arquivos([start.bat](https://pastebin.com/raw/FtKCvMSV), [stop.bat](https://pastebin.com/raw/eh5C6PWg) e [isOpen.bat](https://pastebin.com/raw/e4605pgQ)) coloque os arquivos na pasta **Server**

# Executar
> Para iniciar o serviço do mongoDB, execute(como Administrador) o arquivo **start.bat**

# Desligar
> Para desligar o serviço do mongoDB, execute(como Administrador) o arquivo **stop.bat**

# Verificar
> Para verificar o serviço do mongoDB, execute(como Administrador) o arquivo **isOpen.bat**

# Conclusão
> O mongoDB foi instalado e já pode ser usado no NDZServer