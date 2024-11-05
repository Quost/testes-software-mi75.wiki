# Conceito
Nesta seção, abordaremos o que é o Selenium, suas funcionalidades principais e como ele pode ser utilizado para automação de testes em aplicações web.

Selenium é um framework para testar aplicativos web. O Selenium fornece uma ferramenta de reprodução para a criação de testes funcionais sem a necessidade de aprender uma linguagem de script de teste. Ele executa testes de funcionalidades da aplicação web e testes de compatibilidade entre browser e plataformas diferentes.

# Instalação
Aqui, você encontrará um guia passo a passo para configurar o Selenium no seu ambiente de desenvolvimento, incluindo dicas e soluções para possíveis problemas.

## VISUAL CODE
Abra o terminal no VSCode (pode usar o atalho Ctrl + `).

Instale o Selenium usando o pip (gerenciador de pacotes do Python). Digite o seguinte comando:

pip install selenium
Baixe o driver do navegador que você pretende usar (por exemplo, ChromeDriver para o Google Chrome). Você pode encontrar o driver correspondente à versão do seu navegador no site oficial do Selenium ou diretamente do site do desenvolvedor do navegador.

Mova o driver para uma pasta de sua escolha e adicione o caminho dessa pasta ao seu script Python. Por exemplo:


from selenium import webdriver driver = webdriver.Chrome(executable_path='/caminho/para/chromedriver.exe')

Execute seu script para verificar se tudo está funcionando corretamente.

Video de onde foi retirado os dados: https://youtu.be/agokMMCnCTw

## INTELLIJ
Documentação do Intellij:
https://www.jetbrains.com/help/idea/selenium.html#modify_run_debug_config 


## IDE
