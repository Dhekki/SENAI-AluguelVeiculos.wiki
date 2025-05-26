# 🛠️ Instruções para clonar o repositório

Siga os passos abaixo para clonar o repositório do projeto e começar a trabalhar.

---

## 1️⃣ Acesse o terminal

Abra o **terminal do Visual Studio Code** ou o **Git Bash**.

---

## 2️⃣ Escolha um local para clonar o repositório

Navegue até a pasta onde deseja salvar o projeto usando o comando `cd`.

Exemplo:

```bash
cd C:\Users\Nome_do_usuario\Documents\03-Cursos\02-Programacao\
```

> 💡 Substitua `Nome_do_usuario` pelo nome do seu usuário no Windows.

---

## 3️⃣ Clone o repositório

Use o comando abaixo para clonar o repositório do projeto:

```bash
git clone https://github.com/Dhekki/SENAI-AluguelVeiculos.git
```

---

## 4️⃣ Acesse a pasta do projeto

Depois que a clonagem terminar, acesse a pasta clonada:

```bash
cd C:\Users\Nome_do_usuario\Documents\03-Cursos\02-Programacao\SENAI-AluguelVeiculos
```

---

## 5️⃣ Veja todas as branches remotas disponíveis

Use o comando abaixo para listar todas as branches disponíveis no repositório remoto:

```bash
git branch -r
```

---

## 6️⃣ Acesse a branch `master`

A branch `master` é a versão **beta** do nosso projeto. Para acessá-la, use:

```bash
git checkout master
```

> ⚠️ A versão final do projeto será lançada na branch `main`.

---

## 7️⃣ Faça suas modificações

Realize as alterações necessárias no projeto.

---

## 8️⃣ Salve suas modificações localmente

Após codar, use o comando abaixo para adicionar todas as alterações:

```bash
git add -A
```

---

## 9️⃣ Crie um commit com sua mensagem

Crie um commit explicando o que foi alterado:

```bash
git commit -a -m "Exemplo: criei a função listar do projeto"
```

---

## 🔟 Envie suas alterações para o repositório remoto

Use o comando abaixo para enviar as alterações para o GitHub:

```bash
git push
```

> 👤 O administrador ou outro membro da equipe irá revisar e realizar a mesclagem (merge) se necessário.

---

## 🔐 Autenticação no GitHub

Se for sua primeira vez usando o Git, ele pode solicitar seu **e-mail e senha** ou **token de acesso**. Certifique-se de estar logado corretamente para conseguir enviar alterações.

---