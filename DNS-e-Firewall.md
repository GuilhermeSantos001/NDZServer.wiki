# Servidor DNS
> Você pode usar o [noip](https://www.noip.com/) para ter um DNS free

# Crie seu DNS
> Se o seu roteador tiver a função **IP Dinâmico** faça uma reserva de IP fixo no DHCP

![Exemplo_1](https://i.imgur.com/V5pa6M7.png)

# Baixe o aplicativo para atualizar o seu DNS
![Exemplo_2](https://i.imgur.com/UiQkz8o.png)
> Caso seu modem tenha a função para Nome do Domínio Pessoal (DNS Dinâmico) use, você não precisa baixar o aplicativo. 

# Verifique seu DNS antes dos 30 dias!
> O noip utiliza uma política para limpar qualquer DNS inativo

# Liberar acesso no Firewall
> O seu servidor deve está com a porta liberada no seu firewall

# Pesquise por firewall
![Exemplo_3](https://i.imgur.com/ZNrh6LJ.png)

# Configurações avançadas
![Exemplo_4](https://i.imgur.com/QYS3Lbf.png)

# Regra de Entrada
![Exemplo_5](https://i.imgur.com/mnrpgfF.png)

# Nova Regra...
![Exemplo_6](https://i.imgur.com/2hxWsNd.png)

# Porta
![Exemplo_7](https://i.imgur.com/lCAprHk.png)

# TCP e UDP
> Você vai criar 2 regras uma para TCP e outra igual para UDP

![Exemplo_8](https://i.imgur.com/gWfM0IH.png)
***
> Termine a configuração, o restante das opções são particulares do usuário

# Aplique o node.js as regras
> Abra as regras que você acabou de criar e vá até **Programas e Serviços** e coloque o caminho do seu executável **node.exe**

![Exemplo_9](https://i.imgur.com/Xzeu2h1.png)

# Para finalizar libere a porta do servidor no seu roteador