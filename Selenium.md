# Conceito
Nesta seção, abordaremos o que é o Selenium, suas funcionalidades principais e como ele pode ser utilizado para automação de testes em aplicações web.

Selenium é um framework para testar aplicativos web. O Selenium fornece uma ferramenta de reprodução para a criação de testes funcionais sem a necessidade de aprender uma linguagem de script de teste. Ele executa testes de funcionalidades da aplicação web e testes de compatibilidade entre browser e plataformas diferentes.

# Instalação
Aqui, você encontrará um guia passo a passo para configurar o Selenium no seu ambiente de desenvolvimento, incluindo dicas e soluções para possíveis problemas.

## VISUAL CODE

## INTELLIJ
### Bainxando o Selenium pelo Plugin
OBS: IntelliJ Community não possui Selenium, por isso o passo a passo refere-se a versão 2024.2.4

Antes de acessar a documentação, é necessário verificar se o pluggin do Selenium está instalado, para isso siga os próximos passos:

![image](https://github.com/user-attachments/assets/600fa7e8-004b-4d91-bfad-bdc70c25866b)
Clique na opção Sellenium se já possuir e siga para a documentação, caso contrario, clique em Plugins, conforme a imagem abaixo:

![image](https://github.com/user-attachments/assets/87833f12-7954-458c-b982-73e3df4c3bd8)
Após isso em Marketplace procure por Test Automation e instale, após siga para a documentação.

![image](https://github.com/user-attachments/assets/455adeef-97fa-4129-890a-54f87861e5da)

### Baixando o selenium pelas dependencias do maven

Buscando as dependencias do selenium para o maven

Link WebDriverManager - https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager/5.9.2
Link SeleniumChromeDriver - https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver

Ao acessar um dos links clique no local indicado  e na ultima versão disponível 

![DowloadWebDriverManager](https://github.com/user-attachments/assets/bf7fb35a-378c-405b-9ad4-b5f22c4ba108)

Após escolher a versão, irá abrir a aba indicada abaixo, após isso, copie a dependencia que esta na caixa de teto indicada e adicione ela a suas dependencias no pom.xml 

![DependenciasImagem](https://github.com/user-attachments/assets/15d17237-3c9c-4c88-b195-97ed20494829)

Após fazer isso com o primeiro link, repita o processo para o segundo link.

Pronto! Ao adicionar as dependencias no maven, atualize-a e pronto, o selenium está intalado ! 

### Exemplo de código:
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class Teste {
    public static void main(String[] args) {

        WebDriverManager.chromedriver().setup();

        // Cria uma instância do WebDriver
        WebDriver driver = new ChromeDriver();

        try {
            // Acesse o site da WEG
            driver.get("https://www.weg.net/institutional/BR/pt/");

            // buscar um elemento (como um botão ou link) na página
            WebElement searchButton = driver.findElement(By.linkText("Saiba mais"));
            searchButton.click(); // Clica no botão de "Nossos Produtos"

            // Outra ação: pegar o título da página e imprimir
            System.out.println("Título da nova página: " + driver.getTitle());

        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // Feche o navegador
            driver.quit();
        }
    }
}



### Documentação do Intellij:
https://www.jetbrains.com/help/idea/selenium.html


## IDE
