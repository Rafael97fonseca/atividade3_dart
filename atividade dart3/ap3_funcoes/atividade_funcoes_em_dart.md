# Funções em Dart — Guia Completo

## 1. Quais cuidados devo ter ao criar funções em Dart?

Ao criar funções em Dart, algumas boas práticas ajudam a melhorar **legibilidade**, **manutenção** e **performance** do código.

### Definir corretamente o tipo de retorno

Evite usar `dynamic` ou omitir tipos quando possível.

✅ Exemplo recomendado:

```dart
int somar(int a, int b) {
  return a + b;
}
```

❌ Menos recomendado:

```dart
somar(a, b) {
  return a + b;
}
```

O primeiro exemplo deixa claro:

- retorno → `int`
- parâmetros → `int`

Isso reduz erros.

---

### Funções devem ter responsabilidade única

Cada função deve executar **uma tarefa específica**.

❌ Exemplo ruim:

```dart
void processarUsuario() {
  validarLogin();
  salvarBanco();
  enviarEmail();
  gerarRelatorio();
}
```

✅ Melhor prática:

```dart
void validarUsuario(){}

void salvarUsuario(){}

void enviarEmail(){}
```

---

### Evitar funções muito grandes

Funções extensas dificultam:

- leitura
- manutenção
- testes

Idealmente, devem ser:

- pequenas
- claras
- reutilizáveis

---

### Nomear funções corretamente

Use nomes claros e descritivos.

✅ Bom:

```dart
calcularTotal()
enviarMensagem()
buscarProduto()
```

❌ Ruim:

```dart
f1()
teste()
coisa()
```

---

### Evitar excesso de parâmetros

Muitos parâmetros tornam a função confusa.

❌ Exemplo:

```dart
criarUsuario(nome, idade, email, cidade, cpf, telefone)
```

Prefira parâmetros nomeados.

---

## 2. Posso chamar minha função dentro dela mesma?

Sim.

Isso é chamado de **recursividade**.

Uma função pode executar ela mesma.

### Exemplo: Fatorial

```dart
int fatorial(int n) {

  if (n <= 1) {
    return 1;
  }

  return n * fatorial(n - 1);

}
```

Chamando:

```dart
fatorial(4)
```

Processo:

```txt
4 × fatorial(3)
4 × 3 × fatorial(2)
4 × 3 × 2 × fatorial(1)
= 24
```

### Atenção: condição de parada

Toda recursão precisa de condição de parada.

❌ Errado:

```dart
void infinito() {
  infinito();
}
```

Resultado:

```txt
Stack Overflow
```

---

## 3. Existe limite de parâmetros em uma função?

Tecnicamente o Dart suporta vários parâmetros.

Porém, **não é recomendado exagerar**.

❌ Exemplo ruim:

```dart
void cadastrar(
  nome,
  idade,
  cpf,
  email,
  telefone,
  cidade,
  endereco,
  cep,
  genero,
  salario
){}
```

### Soluções melhores

### Usar parâmetros nomeados

```dart
void cadastrar({
  required String nome,
  required int idade,
  required String email,
}){}
```

### Criar uma classe

```dart
class Usuario {

  String nome;
  int idade;

  Usuario(this.nome,this.idade);

}
```

Uso:

```dart
void salvarUsuario(Usuario usuario){}
```

---

## 4. É recomendado usar `dynamic` nos parâmetros?

Geralmente **não**.

`dynamic` remove a segurança de tipos.

### Exemplo:

```dart
void imprimir(dynamic valor) {
  print(valor);
}
```

Aceita qualquer valor:

```dart
imprimir(10);
imprimir("Olá");
imprimir(true);
```

---

### Problema do `dynamic`

```dart
void dobrar(dynamic numero) {
  print(numero * 2);
}
```

Se alguém fizer:

```dart
dobrar("abc");
```

Pode gerar comportamentos inesperados.

---

### Melhor alternativa

```dart
void dobrar(int numero) {
  print(numero * 2);
}
```

---

### Quando usar `dynamic`?

Casos específicos:

- JSON
- APIs
- bibliotecas genéricas
- dados desconhecidos

Exemplo comum:

```dart
Map<String, dynamic> json;
```

---

## 5. Quando usar valores opcionais e valores requeridos?

Dart possui:

- parâmetros opcionais
- parâmetros obrigatórios (`required`)

---

### Parâmetros obrigatórios (`required`)

Devem ser informados obrigatoriamente.

```dart
void cadastrar({
  required String nome,
  required int idade
}){}
```

Uso:

```dart
cadastrar(
  nome:"Rafael",
  idade:20
);
```

Se esquecer:

```txt
Erro de compilação
```

---

### Parâmetros opcionais posicionais

Utilizam `[]`.

```dart
void saudacao(String nome, [String? sobrenome]) {
  print("$nome $sobrenome");
}
```

Pode chamar:

```dart
saudacao("Rafael");
```

ou

```dart
saudacao("Rafael","Fonseca");
```

---

### Parâmetros opcionais nomeados

Utilizam `{}`.

```dart
void criarConta({
  String? email
}){}
```

---

### Quando usar?

**Use `required` quando:**

o dado for essencial.

Exemplo:

```dart
login(email, senha)
```

---

**Use opcional quando:**

o dado for complementar.

Exemplo:

```dart
criarPerfil(
  nome,
  fotoPerfil opcional
)
```

---

## 6. O que são parâmetros nomeados?

São parâmetros identificados pelo **nome** durante a chamada.

Utilizam `{}`.

### Exemplo:

```dart
void cadastrar({
  required String nome,
  required int idade
}) {

  print(nome);
  print(idade);

}
```

Uso:

```dart
cadastrar(
  nome:"Rafael",
  idade:25
);
```

---

### Vantagens

### Mais clareza

Sem parâmetros nomeados:

```dart
criarUsuario("Rafael",25,true,false);
```

Difícil entender.

---

Com parâmetros nomeados:

```dart
criarUsuario(
  nome:"Rafael",
  idade:25,
  ativo:true,
  admin:false
);
```

Muito mais claro.

---

### Ordem não importa

```dart
criarUsuario(
  idade:25,
  nome:"Rafael"
);
```

Funciona normalmente.

---

## 7. Quais métodos existem para variáveis do tipo `Function` em Dart?

Em Dart, funções são **objetos de primeira classe**.

Você pode armazená-las em variáveis.

### Exemplo:

```dart
Function saudacao = () {
  print("Olá");
};
```

Executar:

```dart
saudacao();
```

---

### Método `call()`

Toda função possui `call()`.

```dart
void ola() {
  print("Olá");
}
```

Chamada tradicional:

```dart
ola();
```

Com `call()`:

```dart
ola.call();
```

Mesmo resultado.

---

### Passar função como parâmetro

```dart
void executar(Function acao) {
  acao();
}
```

Uso:

```dart
executar(() {
  print("Executando");
});
```

---

### Retornar funções

```dart
Function multiplicador(int valor){

  return (int numero){
    return numero * valor;
  };

}
```

Uso:

```dart
var dobro = multiplicador(2);

print(dobro(10));
```

Saída:

```txt
20
```

---

## 8. Diferença entre `olaMundo` e `olaMundo()`

Suponha:

```dart
void olaMundo() {
  print("Olá mundo");
}
```

---

### `olaMundo()`

Executa a função.

```dart
olaMundo();
```

Saída:

```txt
Olá mundo
```

---

### `olaMundo`

Sem parênteses **não executa**.

Apenas referencia a função.

Exemplo:

```dart
print(olaMundo);
```

Saída semelhante:

```txt
Closure: () => void
```

---

### Exemplo prático

Guardar função em variável:

```dart
var minhaFuncao = olaMundo;
```

Executar depois:

```dart
minhaFuncao();
```

---

### Analogia simples

```txt
olaMundo
```

→ endereço/referência da função.

```txt
olaMundo()
```

→ execução da função.

---

## Resumo Geral

| Conceito | Explicação |
|----------|-------------|
| Boas práticas | Tipagem forte, funções pequenas, nomes claros |
| Recursividade | Função chama ela mesma |
| Limite de parâmetros | Existe, mas evitar muitos |
| dynamic | Evitar quando possível |
| required | Dados obrigatórios |
| Opcional | Dados complementares |
| Parâmetros nomeados | `{}` + maior clareza |
| Function | Funções podem virar variáveis |
| `olaMundo` | Referência |
| `olaMundo()` | Execução |