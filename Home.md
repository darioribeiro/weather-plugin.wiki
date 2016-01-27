Olá, bem - vindos.

O plugin visa a facilidade na hora de importar temperaturas através da API do yahoo.

Para utilizar o plugin basta criar uma div, setar um ID :

`<div id="temp">
	<span class="temp-min"></span>
	<span class="temp-max"></span>
	<span class="temp-texto"></span>
</div>`


Veja acima que há spans com classes dentro. Através dessas classes serão mostradas temperaturas máximas e mínimas, bem como o texto que, basicamente, diz se como está o dia na cidade.

Então, você deve inicializar a div.

`var req = $('#temp').weather({
		'cidade':"nome da cidade"
	});`

A partir dai, você já terá as informações básicas.

Entretanto se você quiser tratar as informações de outra forma e precisa de um objeto para isso, basta fazer isto:

`var req = $('#temp').weather({
		'cidade':"Capão da Canoa"
	});

	$.when( req ).done( () => {
		var x = $('#temp').weather('getValue');
		console.log(x);

	});`