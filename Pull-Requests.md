# Como Criar um Pull Request

Um **Pull Request (PR)** é usado para propor alterações no código de um repositório, permitindo revisão antes de integrar as mudanças à branch principal (dev).


## Passo a Passo

<img alt="Frame 5000" src="https://github.com/user-attachments/assets/4ea3fac4-0573-42b2-93ce-40b5969f1a2d" />

### 1️⃣ Escolher as Branches para Comparação  
Na parte superior da tela, selecione:  
- **Base**: branch que receberá as mudanças (nosso caso, `dev`)  
- **Compare**: branch que contém as alterações que você quer enviar.

### 2️⃣ Adicionar um Título  
Digite um **título descritivo** para o seu PR, de acordo com a US.  
💡 Exemplo: *"US02 - Implementa tela de login e seus componentes"*.

### 3️⃣ Escrever uma Descrição  
Explique as alterações feitas. Inclua:
- Objetivo do PR  
- Mudanças principais  
- Qualquer informação relevante para o revisor 

> Capturas de tela são bem-vindas!

💡 Você pode usar **Markdown** para formatar o texto.

### 4️⃣ Definir Responsável 
Na seção **Assignees**, atribua-se como responsável pelo PR.
💡 É possível atribuir mais de uma pessoa, em caso de trabalho colaborativo.

### 5️⃣ Adicionar Labels *(Opcional)*  
Não se preocupar com labels, o pipeline irá automaticamente atribuir labels de acordo com regras pré-definidas.

### 6️⃣ Criar Pull Request  
Após preencher todas as informações, clique em **Create pull request**.

## Dicas Extras
- Antes de criar o PR, sempre faça **commit** e **push** das suas alterações para a branch correta.
- Utilize *commits* pequenos e bem organizados para facilitar a revisão.
- Sempre revise seu próprio código antes de abrir o PR.

> **Importante**  
> Os **assignees** (responsáveis) devem acompanhar ativamente seus Pull Requests.  
> Enquanto um PR não for revisado e mesclado, ele permanece **sob responsabilidade do assignee**.  
> Isso significa monitorar comentários, realizar ajustes solicitados e garantir que as alterações estejam sempre atualizadas com a branch base.  
> Um PR parado pode atrasar o fluxo de desenvolvimento e impactar o trabalho de outros membros da equipe.


