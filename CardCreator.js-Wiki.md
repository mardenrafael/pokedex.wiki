
[Functions](#Functions)

### Functions:

1. #### generate_card:

         generate_card(pokemon_data)

    Recebe como único parâmetro um objeto JSON com os dados do Pokémon e retorna uma div formatada com as classes para ser inserida dentro do site.

2. #### show_more_info:

        show_more_info(pokemon_data)

    Recebe como único parâmetro um objeto JSON com os dados do Pokémon e exibe um Card com as informações detalhadas

3. #### #generate_element:


**Esta função é privada só pode ser usada dentro do escopo da classe CardCreator**


        #generate_element(Element, Attributes = null, Parent = null)
    
   Recebe três parâmetros:
* `Element` - Uma **String** com o nome do Elemento que deve ser criado
* `Attributes` - Um **Object** com as chaves sendo os Atributos que vão ser adicionados e os valores sendo os valores dos atributos

    por exemplo:

    ```
    {
        class: "classe a classe b ...",
        id: "id",
        ...
    }
    ```
* `Parent` - Um **HTMLElement** que vai ser pai do elemento que esta sendo criado

    por exemplo:

    ```
    #generate_element("section", { class: "a", id: "id" }, div)
    ```
    Resultado:

    ```
    <div>
        <section class="a" id="id"></section>
    </div>
    ```