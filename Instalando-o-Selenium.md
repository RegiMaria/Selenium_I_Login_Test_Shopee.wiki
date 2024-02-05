# Instalando o Selenium

## 1. Instalação do Selenium com pip

Abra o terminal ou prompt de comando e execute o seguinte comando:

```bash
pip install selenium
```
Isso instalará a biblioteca Selenium e suas dependências no seu ambiente Python. Certifique-se de ter o Python e o pip instalados corretamente no seu sistema antes de executar esse comando.

2. Instalação do ChromeDriver (para usuários do Google Chrome)
Você pode baixar o ChromeDriver diretamente do [site oficial do ChromeDriver](https://sites.google.com/chromium.org/driver/).

3. Adicionando o Caminho do ChromeDriver ao PATH do Sistema
Depois de baixar o ChromeDriver, siga estas etapas:

a. Extraia o arquivo do ChromeDriver para um local de sua escolha.

b. Copie o caminho do diretório onde o ChromeDriver está localizado.

c. Clique com o botão direito em "Este PC" ou "Meu Computador" no desktop ou no menu Iniciar e selecione "Propriedades".

d. Clique em "Configurações avançadas do sistema".

e. Clique no botão "Variáveis de Ambiente".

f. Na seção "Variáveis do Sistema", encontre a variável chamada "Path" e clique em "Editar".

g. Clique em "Novo" e adicione o caminho para o diretório onde o ChromeDriver está localizado.

h. Clique em "OK" para fechar todas as janelas.

4. Fornecendo o Caminho para o Selenium no Seu Script
Em seu script Selenium, forneça o caminho diretamente assim:
```
from selenium import webdriver

chrome_path = "C:\\caminho\\para\\chromedriver.exe"
driver = webdriver.Chrome(executable_path=chrome_path)
```

Substitua "/caminho/para/chromedriver" pelo caminho real onde você extraiu o ChromeDriver.

5. Inicializando o WebDriver pela Primeira Vez e Abrindo uma Página Web
``` from selenium import webdriver

# Inicializar o WebDriver (Chrome neste exemplo)
driver = webdriver.Chrome()

# Abrir uma página web (substitua a URL pela sua página desejada)
url = "https://www.exemplo.com"
driver.get(url)

# Aguarde alguns segundos para garantir que a página seja carregada completamente (opcional)
driver.implicitly_wait(10)

# Fechar o navegador
driver.quit()
````
