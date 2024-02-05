        Welcome to the Selenium_I_Login_Test_Shopee wiki!
       AUTOMAÇÃO PARA LOGIN TEST DE PÁGINA WEB USANDO SELENIUM
# Índice

1. [Instalando o Selenium](#Instalando-o-Selenium)
2. [Script Procedural](#script-procedural)
3. [Script POM - Page Object Model](#script-pom---page-object-model)

## Instalando o Selenium
- Instruções para instalar o Selenium em Python.

Instalação do Selenium com pip
Abra o terminal ou prompt de comando e execute o seguinte comando:
```
pip install selenium
```
Isso instalará a biblioteca Selenium e suas dependências no seu ambiente Python. Certifique-se de ter o Python e o pip instalados corretamente no seu sistema antes de executar esse comando.

Instalação do ChromeDriver (para usuários do Google Chrome)
Você pode baixar o ChromeDriver diretamente do [site oficial do ChromeDriver](https://sites.google.com/chromium.org/driver/).

Adicionando o Caminho do ChromeDriver ao PATH do Sistema Depois de baixar o ChromeDriver, siga estas etapas:

a. Extraia o arquivo do ChromeDriver para um local de sua escolha.

b. Copie o caminho do diretório onde o ChromeDriver está localizado.

c. Clique com o botão direito em "Este PC" ou "Meu Computador" no desktop ou no menu Iniciar e selecione "Propriedades".

d. Clique em "Configurações avançadas do sistema".

e. Clique no botão "Variáveis de Ambiente".

f. Na seção "Variáveis do Sistema", encontre a variável chamada "Path" e clique em "Editar".

g. Clique em "Novo" e adicione o caminho para o diretório onde o ChromeDriver está localizado.

h. Clique em "OK" para fechar todas as janelas.

Fornecendo o Caminho para o Selenium no Seu Script Em seu script Selenium, forneça o caminho diretamente assim:
```
from selenium import webdriver

chrome_path = "C:\\caminho\\para\\chromedriver.exe"
driver = webdriver.Chrome(executable_path=chrome_path)
```
Substitua "/caminho/para/chromedriver" pelo caminho real onde você extraiu o ChromeDriver.

Inicializando o WebDriver pela Primeira Vez e Abrindo uma Página Web
```
# Inicializar o WebDriver (Chrome neste exemplo)
driver = webdriver.Chrome()

# Abrir uma página web (substitua a URL pela sua página desejada)
url = "https://www.exemplo.com"
driver.get(url)

# Aguarde alguns segundos para garantir que a página seja carregada completamente (opcional)
driver.implicitly_wait(10)

# Fechar o navegador
driver.quit()
```
## Script Procedural
- [Exemplo de script procedural para login](https://github.com/RegiMaria/Selenium_I_Login_Test_Shopee/blob/main/login_test.ipynb)

No script procedural as ações e interações são realizadas diretamente no script principal sem encapsulamento em classes e não possui métodos específicos. Nele as ações são executadas em ordem sequencial no script principal e por carecer de modularidade, torna difícil dividir o código em partes independentes e reutilizáveis. Além disso, ações e lógica de interação podem estar entrelaçadas, dificultando a compreensão e a manutenção isolada de cada parte. Atualizações ou mudanças no script podem tornar o código menos ágil, especialmente se diferentes partes do código precisarem ser manipuladas simultaneamente.


- Outros detalhes sobre a abordagem procedural:

É importante observar que, embora esse script seja mais procedural, ele ainda está interagindo com elementos da página e realizando ações no navegador usando o Selenium WebDriver. Ele está, de certa forma, automatizando interações com a interface do usuário, mas não segue a estrutura de um Page Object Model (POM) orientado a objetos.


## Script POM - Page Object Model

- Estrutura do projeto POM:

Ao formatar o scrip, criando classes(que encapsulam lógicas de interação), e chamadas de métodos (que realizam ações) temos um código orientado a objetos e quando aplicado a automação de teste web, afirmamos que este é um padrão de design Page Object Model (POM).
Podemos dizer que em uma abordagem mais orientada a objetos ou POM, você criaria classes específicas para representar as páginas ou componentes da aplicação, e os métodos dessas classes encapsulariam a lógica de interação para realizar ações nessas páginas. 

- Como organizar Page Objects.
```
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class ShopeeHomePage:
    def __init__(self, driver):
        self.driver = driver

    def accept_cookie(self):
        try:
            cookie_button = WebDriverWait(self.driver, 10).until(
                EC.element_to_be_clickable((By.XPATH, '//*[@id="main"]/div/div[5]/div/div[3]/button[2]'))
            )
            cookie_button.click()
        except Exception as e:
            print(f"Erro ao rejeitar cookie: {e}")

    def navigate_to_login_page(self):
        # Adicione lógica aqui para navegar para a página de login, se necessário
        pass

class LoginPage:
    def __init__(self, driver):
        self.driver = driver

    def wait_for_login_page_to_load(self):
        WebDriverWait(self.driver, 10).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="main"]/div/div[2]/div/div/div/div[2]/div/div[2]/form/div[1]/div[1]/input'))
        )

    def enter_email(self, email):
        email_input = self.driver.find_element(By.XPATH, '//*[@id="main"]/div/div[2]/div/div/div/div[2]/div/div[2]/form/div[1]/div[1]/input')
        email_input.clear()
        email_input.send_keys(email)

    def enter_password(self, password):
        senha_input = self.driver.find_element(By.XPATH, '//*[@id="main"]/div/div[2]/div/div/div/div[2]/div/div[2]/form/div[2]/div[1]/input')
        senha_input.clear()
        senha_input.send_keys(password)

    def click_login_button(self):
        try:
            entrar_button = WebDriverWait(self.driver, 20).until(
                EC.element_to_be_clickable((By.XPATH, '//*[@id="main"]/div/div[2]/div/div/div/div[2]/div/div[2]/form/button'))
            )
            entrar_button.click()
        except Exception as e:
            print(f"Erro ao clicar no botão 'Entrar': {e}")

# Uso do POM
driver = webdriver.Chrome()
driver.get("https://shopee.com.br/")

shopee_home = ShopeeHomePage(driver)
shopee_home.accept_cookie()

login_page = LoginPage(driver)
login_page.wait_for_login_page_to_load()
login_page.enter_email("SEU_EMAIL")
login_page.enter_password("SUA_SENHA_SECRETA")
login_page.click_login_button()

```
- Outras informações relevantes:

Nessa estrutura, as classes se transformam em page objects, e ao instanciarmos uma classe (ou criar objetos de classe) criamos objetos específicos que representam a página de aplicação. No exemplo, as classes ShopeeHomePage e LoginPage são exemplos de Page Objects. No final do script, você instancia objetos das classes ShopeeHomePage e LoginPage usando shopee_home = ShopeeHomePage(driver) e login_page = LoginPage(driver). As instancias de classe então são usadas para chamar métodos que realizam interações específicas. Elas utilizam esses objetos para interagir com a página, chamando métodos específicos dessas classes para realizar ações como aceitar cookies, esperar pela carga da página de login e realizar o login:
```
login_page = LoginPage(driver)
login_page.wait_for_login_page_to_load()
login_page.enter_email("SEU_EMAIL")
login_page.enter_password("SUA_SENHA_SECRETA")
login_page.click_login_button()

```
Essa estrutura é uma parte fundamental da programação orientada a objetos onde você interage com objetos e invoca comportamentos específicos (métodos) associados a esses objetos:

```
objeto.metodo()
```

Essa abordagem  facilita a organização do código e promove a reutilização de código através da criação de classes e objetos. Ainda, facilita a manutenção ao relacionar atualizações às classes (page object) e a escalabilidade, ao lidar de forma eficiente com aumento na complexidade e tamanho do projeto.