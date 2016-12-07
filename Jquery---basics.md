
# Include Jquery Library

`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>`

# Exemple 

`<p id="test1"> Un premier paragraphe. </p>`

`<p id="test2"> Un deuxième paragraphe. </p>`

`<p> Champs d'input : <input type="text" id="test3" value="Mickey Mouse"></p>`

`<button id="btn1"> Ajouter du text </button>`

`<button id="btn2"> Ajouter un block Html </button>`

`<button id="btn3"> Rentrer une valeur</button>`

`<script>`

`$(document).ready(function(){`

    `$("#btn1").click(function(){`

        `$("#test1").text("Hello world!");`

    `});`

    `$("#btn2").click(function(){`
        `$("#test2").html("<b>Hello world!</b>");`
    `});`
    `$("#btn3").click(function(){`
        `$("#test3").val("Dolly Duck");`
    `});`
`});`

`</script>`