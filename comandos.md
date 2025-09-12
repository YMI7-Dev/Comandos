# Comandos para git e github
NEste arquivo iremos fazer um resumo para utilização do git e Github nas aulas de Desenvolvimento web da Fatec Jahu

## Comandos do Terminal
Para ir até C: ou qualquer raiz da unidade do
```bash
cd \
```
**IMPORTANTE** O CD troca de pastas no prompt.

para criar pasta utilizamos o mkdir
```bash
mkdir nome-da-pasta-sem-espaço
```

para entrar na pasta criada utilizamos o CD
```bash
cd nome-da-pasta-sem-espaço
```

Para abrir o explorer na pasta ele com 1 ponto
```bash
explorer .
```
Para voltar a pasta anterior usamos 2 pontos
```bash
cd ..
```

> Estes comandos são utilizados para navegação no windows e devem ser
repetidos conforme a necessidade de cada ação

<br>

## Comando do Git
para utilizar o git precisamos instalar o no computador através do site(https://git-scm.com/).<br>

**OBSERVAÇÂO** Não é possivel versionar uma pasta dentro de outra pasta que já esta sendo versionada pelo git. <br>

Para comecar a versionar uma pasta com o git utilizamos o comando ``ìnit`:
```bash
git init
```

Podemos ver a situação do repositorio a qualquer momento com ``status``:
```bash
git status
```

**VERMELHO** quando os arquivos estão em vermelho, foram criados ou editados ou não estão prontos
para seremsalvos, precisa rodar o ``add``

**VERDE** Quando os arquivos estão verdes, já foram preparados para serem salvos, proximo passo é rodar ``commit``


```bash
git remote add origin <URL>
```

```bash
git push
```

>Na primeira execução deve ser utilizado o push apresentado na pagina da web.

Para receber todas as alteraçoes feitas em outro computador que estão no GitHub para para p computador atual usamos o pull
```bash
git pull
```



