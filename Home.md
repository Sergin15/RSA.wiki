# RSA Encryption Algorithm

## Apresentação

Este trabalho foi realizado como parte da disciplina de Sistemas Distribuídos, ministrada pelo professor [Paulo Henrique de Sousa Barbosa](https://github.com/agenteph), no Instituto Federal de Educação, Ciência e Tecnologia do Maranhão (IFMA) - Campus Imperatriz. O objetivo do trabalho é estudar e implementar o algoritmo de criptografia RSA utilizando a linguagem de programação Go.

### Alunos: 
* [Jonatas Mota da Silva Junior](https://github.com/jonatasmota404/) 
* [Kaleb Carvalho Santos](https://github.com/kalebC)
* [Marcus Vinicius Canuto Silva](https://github.com/marcuscanuto)
* [Rodrigo Bezerra Castro Araújo](https://github.com/rodrigocastrro)
* [Sergio Manoel Claudino Leite](https://github.com/Sergin15/)

## Sobre o Algoritmo RSA

O RSA é um dos algoritmos de criptografia assimétrica mais amplamente utilizados e foi inventado por Ron Rivest, Adi Shamir e Leonard Adleman em 1977. Ele oferece um método seguro para a comunicação e troca de informações confidenciais, sendo amplamente aplicado em sistemas de segurança, como criptografia de dados, assinaturas digitais e troca segura de chaves.

O algoritmo RSA utiliza a matemática dos números primos, função totiente de Euler e o algoritmo de Euclides Estendido para gerar chaves públicas e privadas, criptografar e descriptografar mensagens.

## Visão Geral

O código fornecido implementa o algoritmo de criptografia e descriptografia RSA em Go. Ele fornece uma estrutura chamada `RSA` que encapsula as operações relacionadas ao RSA, como geração de chaves, criptografia e descriptografia de mensagens.

## Cálculo das Variáveis no Algoritmo RSA

O algoritmo RSA utiliza várias variáveis-chave para realizar a criptografia e descriptografia de mensagens. Abaixo está uma explicação de como essas variáveis são calculadas:

1. p e q (Números primos):
   Para gerar a chave pública RSA, o algoritmo requer dois números primos grandes, p e q. Esses números são aleatórios e devem ser escolhidos de forma independente. No código fornecido, os números primos são gerados pelo método `generatePrimeNumber`, que lê uma lista de números primos de um arquivo "primes.csv" e seleciona um número aleatório dessa lista.

2. N (Módulo):
   O valor de N é calculado multiplicando os números primos p e q. Isso é feito no código pela expressão `N = p * q`.

3. Z (Função totiente de Euler):
   A função totiente de Euler, denotada por φ(N), é usada para calcular a quantidade de números inteiros positivos menores que N e coprimos com N. Para o RSA, a função totiente é calculada como φ(N) = (p - 1) * (q - 1), onde p e q são os números primos escolhidos anteriormente.

4. E (Expoente público):
   O valor de E é escolhido de forma que 1 < E < φ(N) e seja coprimo com φ(N). O método `generateENumber` no código gera um número aleatório E e verifica se ele é coprimo com Z (função totiente de Euler). Se não for, um novo número é gerado até que uma condição válida seja atendida.

5. d (Expoente privado):
   O valor de d é calculado utilizando o algoritmo de Euclides Estendido. Ele encontra o inverso multiplicativo de E modulo φ(N), ou seja, um número d tal que (E * d) mod φ(N) = 1. O método `generateDNumber` no código utiliza o método `ModInverse` da biblioteca `big` para calcular o valor de d.

Essas variáveis (p, q, N, Z, E e d) são essenciais para o funcionamento do algoritmo RSA. Através delas, é possível realizar a criptografia e descriptografia de mensagens de forma segura e confiável. É importante ressaltar que a geração adequada e a proteção dessas variáveis são fundamentais para garantir a segurança do sistema de criptografia RSA.

## Estrutura do Código

O código é organizado da seguinte forma:

1. A estrutura `RSA` possui campos para armazenar os números primos, o módulo, o expoente público e o expoente privado necessários para o algoritmo RSA.

2. O método `NewRsa` é o construtor da estrutura `RSA`. Ele verifica se um arquivo chamado "pk" existe. Se o arquivo existir, ele lê os parâmetros RSA (N, E, d) do arquivo. Caso contrário, ele gera novas chaves RSA usando o método `GenerateKeys`.

3. O método `Cifra` é responsável pela criptografia de uma mensagem usando a chave pública RSA. Ele recebe uma mensagem e uma chave pública codificada em base64 como entrada. Ele converte a chave pública nos parâmetros correspondentes (N, E) e realiza a operação de criptografia em cada byte da mensagem usando o algoritmo RSA. A mensagem criptografada é retornada como uma string codificada em base64.

4. O método `Decifra` é responsável pela descriptografia de um texto cifrado usando a chave privada RSA. Ele recebe um texto cifrado codificado em base64 como entrada. Ele decodifica o texto cifrado, realiza a operação de descriptografia em cada número usando o algoritmo RSA e concatena os bytes descriptografados para formar a mensagem original.

5. O método `GetPublicKey` retorna a chave pública RSA como uma string codificada em base64.

6. Os métodos `GenerateKeys`, `generatePrimeNumber`, `generateENumber`, `generateDNumber` e `getPkParameters` são utilizados internamente para gerar os parâmetros das chaves e realizar cálculos necessários para o algoritmo RSA.

## Uso

Para utilizar o código RSA em seu projeto, você pode seguir os seguintes passos:

1. Importe o pacote `rsa` em seu código Go:

   ```go
   import "caminho/para/o/pacote/rsa"
   ```

2. Crie uma instância da estrutura `RSA`:

   ```go
   rsa := rsa.NewRsa()
   ```

   A função `NewRsa` irá verificar se já existe um arquivo "pk" contendo os parâmetros da chave RSA. Se o arquivo existir, os parâmetros serão lidos e utilizados. Caso contrário, novas chaves serão geradas.

3. Para criptografar uma mensagem, utilize o método `Cifra` passando a mensagem e a chave pública:

   ```go
   mensagem := "Mensagem confidencial"
   chavePublica := rsa.GetPublicKey()
   mensagemCifrada := rsa.Cifra(mensagem, chavePublica)
   ```

   O resultado será a mensagem cifrada como uma string codificada em base64.

4. Para descriptografar uma mensagem, utilize o método `Decifra` passando o texto cifrado:

   ```go
   textoCifrado := "texto_cifrado_em_base64"
   mensagemDecifrada := rsa.Decifra(textoCifrado)
   ```

   O resultado será a mensagem original descriptografada.

## Implementação do Chat

Este é o código de implementação do chat no projeto RSA. O chat é um servidor WebSocket que permite a comunicação em tempo real entre os clientes conectados. Ele inclui as seguintes funcionalidades:

* Envio e recebimento de mensagens cifradas e decifradas utilizando o algoritmo RSA.
### Requisitos

Certifique-se de ter os seguintes pacotes importados no seu projeto:

```go
import (
	b64 "encoding/base64"
	"fmt"
	"io/ioutil"
	"jrsa/src/rsa"
	"log"
	"net/http"
	"strings"

	"github.com/gorilla/websocket"
)
```

## Funcionalidades
### `chatHandler`
Esta função é responsável por lidar com as requisições WebSocket e gerenciar a troca de mensagens entre os clientes.

```go
func chatHandler(w http.ResponseWriter, r *http.Request) {
	// ParseForm analisa o formulário da requisição HTTP
	if err := r.ParseForm(); err != nil {
		fmt.Fprintf(w, "ParseForm() err: %v", err)
		return
	}

	// Upgrade atualiza a conexão do servidor HTTP para o protocolo WebSocket
	upgrader.CheckOrigin = func(r *http.Request) bool { return true }
	conn, err := upgrader.Upgrade(w, r, nil)
	if err != nil {
		log.Print("upgrade failed: ", err)
		return
	}
	defer conn.Close()

	for {
		// ReadMessage lê uma mensagem WebSocket do cliente
		mt, msg, err := conn.ReadMessage()
		if err != nil {
			log.Println("read failed:", err)
			break
		}

		// Escreve a mensagem de volta para o cliente
		err = conn.WriteMessage(mt, []byte(msg))
		if err != nil {
			log.Println("write failed:", err)
			break
		}
	}
}
```
### `chatHandlerPk`

Esta função trata a requisição GET para obter a chave pública.

```go

func chatHandlerPk(w http.ResponseWriter, r *http.Request) {
	// Verifica se o caminho da URL é "/chat/pk"
	if r.URL.Path != "/chat/pk" {
		http.Error(w, "404 not found.", http.StatusNotFound)
		return
	}

	// Verifica se o método da requisição é GET
	if r.Method != "GET" {
		http.Error(w, "Method is not supported.", http.StatusNotFound)
		return
	}

	// Cria uma nova instância do objeto RSA
	rsa := rsa.NewRsa()

	// Obtém a chave pública
	pk := rsa.GetPublicKey()

	// Configura os cabeçalhos da resposta
	w.Header().Set("Content-Type", "text/plain; charset=utf-8")
	w.Header().Set("Access-Control-Allow-Origin", "*")
	w.Header().Set("Access-Control-Allow-Credentials", "true")
	w.Header().Set("Access-Control-Allow-Methods", "GET")
	w.WriteHeader(http.StatusOK)

	// Retorna a chave pública como resposta
	fmt.Fprintf(w, "{\"pk\": \"%s\"}", pk)
}
```
### `chatHandlerCifra`

Esta função lida com a requisição POST para cifrar uma mensagem.

```go
func chatHandlerCifra(w http.ResponseWriter, r *http.Request) {
	// Lê o corpo da requisição
	body, _ := ioutil.ReadAll(r.Body)

	// Verifica se o caminho da URL é "/chat/cifra"
	if r.URL.Path != "/chat/cifra" {
		http.Error(w, "404 not found.", http.StatusNotFound)
		return
	}

	// Verifica se o método da requisição é POST
	if r.Method != "POST" {
		http.Error(w, "Method is not supported.", http.StatusNotFound)
		return
	}

	// Configura os cabeçalhos da resposta
	w.Header().Set("Content-Type", "text/plain;")
	w.Header().Set("Access-Control-Allow-Origin", "*")
	w.Header().Set("Access-Control-Allow-Credentials", "true")
	w.Header().Set("Access-Control-Allow-Methods", "POST")
	w.WriteHeader(http.StatusOK)

	// Decodifica a mensagem recebida e divide em partes
	msgDecoded, _ := b64.StdEncoding.DecodeString(string(body))
	msgDecodeSplited := strings.Split(string(msgDecoded), "|")
	
	// Cria uma nova instância do objeto RSA
	rsa := rsa.NewRsa()

	// Cifra a mensagem
	msgCifrada := rsa.Cifra(msgDecodeSplited[0], msgDecodeSplited[1])

	// Retorna a mensagem cifrada como resposta
	fmt.Fprintf(w, "{\"msg\": \"%s\"}", msgCifrada)
}
```
### `chatHandlerDecifra`

Esta função lida com a requisição POST para decifrar uma mensagem.

```go
func chatHandlerDecifra(w http.ResponseWriter, r *http.Request) {
	// Lê o corpo da requisição
	body, _ := ioutil.ReadAll(r.Body)

	// Verifica se o caminho da URL é "/chat/decifra"
	if r.URL.Path != "/chat/decifra" {
		http.Error(w, "404 not found.", http.StatusNotFound)
		return
	}

	// Verifica se o método da requisição é POST
	if r.Method != "POST" {
		http.Error(w, "Method is not supported.", http.StatusNotFound)
		return
	}

	// Configura os cabeçalhos da resposta
	w.Header().Set("Content-Type", "text/plain;")
	w.Header().Set("Access-Control-Allow-Origin", "*")
	w.Header().Set("Access-Control-Allow-Credentials", "true")
	w.Header().Set("Access-Control-Allow-Methods", "POST")
	w.WriteHeader(http.StatusOK)

	// Cria uma nova instância do objeto RSA
	rsa := rsa.NewRsa()

	// Decifra a mensagem
	msgDecoded := rsa.Decifra(string(body))

	// Retorna a mensagem decifrada como resposta
	fmt.Fprintf(w, "{\"msg\": \"%s\"}", msgDecoded)
}
```
### `Serve`

Esta função inicia o servidor HTTP e configura os manipuladores de rota.

```go
func Serve() {
	// Configura o servidor de arquivos estáticos
	fileServer := http.FileServer(http.Dir("./public"))
	http.Handle("/", fileServer)

	// Configura os manipuladores de rota para as funcionalidades do chat
	http.HandleFunc("/chat/cifra", chatHandlerCifra)
	http.HandleFunc("/chat/decifra", chatHandlerDecifra)
	http.HandleFunc("/chat/pk", chatHandlerPk)
	http.HandleFunc("/chat", chatHandler)

	// Inicia o servidor na porta 8080
	fmt.Printf("Starting server at port 8080\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
```
## Uso
Para iniciar o servidor de chat, chame a função Serve() no ponto de entrada do seu programa. Certifique-se de que os pacotes necessários estão importados e que as rotas estão configuradas corretamente. O servidor será iniciado na porta 8080.

### Exemplo de uso:

```go
package main

import (
	"fmt"
	"jrsa/src/rsa"
	"jrsa/src/chat"
)

func main() {
	// Cria uma nova instância do objeto RSA
	rsa := rsa.NewRsa()

	// Mensagem a ser cifrada
	msg := "Olá mundo"

	// Obtém a chave pública
	pk := rsa.GetPublicKey()

	// Cifra a mensagem utilizando a chave pública
	msgCifrada := rsa.Cifra(msg, pk)

	fmt.Println("String ('"+msg+"') Cifrada: ", msgCifrada)
	fmt.Println("String decifrada", rsa.Decifra(msgCifrada))

	// Inicia o servidor de chat
	chat.Serve()
}
```
Certifique-se de ter chamado a função Serve() no seu ponto de entrada, após a cifra e decifra da mensagem com RSA.

## Conclusão

O algoritmo RSA é uma poderosa técnica de criptografia que permite a comunicação segura e a proteção de informações confidenciais. O código fornecido implementa as operações básicas do RSA em Go, facilitando o uso e a integração em projetos que exijam criptografia RSA. Certifique-se de entender completamente os princípios subjacentes e as considerações de segurança ao usar o algoritmo RSA em cenários reais.

Para obter mais informações sobre o algoritmo RSA e suas aplicações, consulte recursos adicionais, como livros de criptografia e documentação oficial.

