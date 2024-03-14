## **Configuração de palavras:**

- A variável palavras armazena uma matriz tridimensional de caracteres. A primeira dimensão representa o nível de dificuldade, a segunda o desafio dentro do nível, e a terceira os caracteres da palavra.
- O código não inclui a geração das palavras, é possível preenchê-la manualmente ou implementar um algoritmo para gerar palavras aleatórias de acordo com o nível de dificuldade.

## **Configuração de cálculos:**

- A variável operações armazena uma matriz tridimensional de inteiros. A primeira dimensão representa o nível de dificuldade, a segunda o desafio dentro do nível, e a terceira os operandos e o operador da operação matemática.
- O código define os operandos e o operador de acordo com o nível de dificuldade, mas você pode adaptar essa lógica para outras operações matemáticas ou gerar operações aleatórias.

## **Posta de melhoria das palavras**

1. Geração aleatória de palavras:

```
C++
#include <random>

// Gera uma palavra aleatória com tamanho entre 5 e 10 caracteres
std::string gerarPalavraAleatoria() {
  std::random_device rd;
  std::mt19937 gen(rd());
  std::uniform_int_distribution<> dist(5, 10);
  int tamanhoPalavra = dist(gen);

  std::string palavra;
  for (int i = 0; i < tamanhoPalavra; i++) {
    // Gera um caractere aleatório entre 'a' e 'z'
    char letra = 'a' + (rand() % 26);
    palavra += letra;
  }

  return palavra;
}

```

2. Adição das palavras no código:

```
C++
// Nível 1
for (int i = 0; i < num_desafios_nivel; i++) {
  palavras[0][i] = gerarPalavraAleatoria();
}

// Nível 2
...

// Nível 3
...

```

3. Exibição da palavra no display LCD:

```
C++
void mostrarPalavra(char palavra[]) {
  lcd.setCursor(0, 0);
  lcd.print("Complete a palavra: ");
  lcd.setCursor(0, 1);
  lcd.print(palavra);
}

```

4. Verificação da resposta do jogador:

```
C++
bool verificarResposta(char palavra[], char resposta) {
  for (int i = 0; i < strlen(palavra); i++) {
    if (palavra[i] != resposta) {
      return false;
    }
  }

  return true;
}
```

5. Exemplo de uso das funções:

```
C++
void jogo_palavras() {
  // Mostra a palavra no display
  mostrarPalavra(palavras[nivel_atual][desafio_atual]);

  // Lê a resposta do jogador
  char resposta = keypad.getKey();

  // Verifica se a resposta está correta
  if (verificarResposta(palavras[nivel_atual][desafio_atual], resposta)) {
    // A resposta está correta
    ...
  } else {
    // A resposta está incorreta
    ...
  }
}
```

- O código utiliza a biblioteca random para gerar palavras aleatórias.
- As funções mostrarPalavra e verificarResposta são exemplos de como mostrar a palavra no display e verificar a resposta do jogador, respectivamente.