## Analyseren 

### User Story
Als member van de tribe wil ik alle members van een squad kunnen bekijken, zodat ik kan zien welke members er in zitten

bijvoorbeeld: grip krijgen op een taak door gesprekken met een opdrachtgever, schrijven van een debriefing, maken van een todo lijst, inventarisatie van bestaande informatie, overzicht creëren, plannen, definition of done etc.

<img width="366" height="350" alt="image" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/112856021/1e81bcdf-342e-4a8e-9417-fbd02cb3b5a8">

We tekende gezamelijk de data model uit op een white board. Hierin vertaalde we het data model naar de Prismic Content Types.

## Ontwerpen
Voor de squadpage hebben wij wat ideeen uitgewerkt op papier, zo ontstond er een definitief ontwerp die is uitgewerkt in figma.

<img width="500" alt="Schermafbeelding 2023-09-21 om 16 38 08" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/112861069/044ea31e-cde1-43f9-8fff-51134e389ad4">

<img width="500" alt="Schermafbeelding 2023-09-21 om 16 38 38" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/112861069/8ad44c9d-3dca-494c-8cf4-88628bef9ca6">


**Schetsen**

Dit is de homepagina schets:

<img width="353" alt="image" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/34092733/d10f37af-bc17-4120-a9a4-07b63ab5319f">


Dit is de squadpagina schets:

<img width="350" alt="image" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/34092733/bf737169-a319-419f-b0d1-83ad4bd6ce40">




## Bouwen
bijvoorbeeld: toepassen van webtechnologie (HTML, CSS, JS), gebruik van tooling, werken volgens conventies en wetgeving, documenteren en bijhouden van een changelog.

### Mohamed:
Voor het bouwen moesten we eerst alles klaarmaken met de slicemachine en prismic.

Nadat dit gebeurd was heb ik de juiste mappen kunnen pullen uit github en ben ik daarna aan de slag gegaan met de navigatie slice. Ik heb een console.log gedaan van de slice zodat je dan als je gaat inspecteren en je in de console kijkt je het object kan zien met alle gegevens die zijn meegegeven. Zo kon ik makkelijk alle gegevens laten zien die opgehaald worden vanuit prismic.

```js
<script>
	/** @type {import("@prismicio/client").Content.NavbarSlice} */
	export let slice;

	console.log(slice)
</script>
```

Daarna ben ik in mijn Welkom slice verder te werk gegaan voor de content die ik uit prismic moest halen:

```html
<article class="allSquads">

		
			<article class="squadA">
				<a class="link" href="/squad-a">
					<img src={slice.items[0].squadimage.url} alt="">
					<h1 class="squadNameA">{slice.items[0].squadname}</h1>
				</a>
			</article>
		

		<article class="squadB">
			<a class="link" href="/squad-b">
				<img src={slice.items[1].squadimage.url} alt="">
				<h1 class="squadNameB">{slice.items[1].squadname}</h1>
			</a>
		</article>
		
	</article>
```

Daarnaast heb ik in mijn styling gebruik gemaakt van custom properties, media queries, keyframes en ben ik vanuit mobile form te werk gegaan na Krijn mij hierop aanwees. 


```css
.navItem:hover{
  animation-name: scale;
  animation-duration: 1s;
  animation-iteration-count: infinite;
}

@keyframes scale {
0%{
  scale: 1;
  color: white;
}

100% {
    scale: 1.3;
	color: aqua;
  }
}
```

```css
@media (max-width: 760px){
  .allSquads{
      display: flex;
      flex-direction: column;
  }
}

@media (min-width: 460px){
  .title{
      margin-left: 40%;
  }
}
```

```css
:root{
	--textColor: white;
	--backgroundColor: black;
	--borderColor: red;
	--squadBorderColor: white;
	--squadBorderSize: 2px;
	--borderSize: 3px;
}
```

### David:
Om de data van de members uit prismic te halen moest ik een manier verzinnen om zit zo efficiënt mogelijk te doen. Een loop zou voor mij de beste optie zijn. Omdat sveltkit nog nieuw van mij was en wist dat een for each loop een een andere manier gebouwd moest worden dan normaal ging ik proberen uit te vogelen hoe ik dit kon bouwen. 

Ik zette in mijn script een console.log(slice). Hierdoor kreeg ik alle data van prismic on mijn console te zien. Nu kon in aan de hand van de console zien wat de pad was naar een specifieke data.

```js
{#each slice.items as item}
	<a class="link" href={item.link.url}><article class="student-card">
		<h2 class="student-name" >{item.name[0].text}</h2>
		<center><img loading="lazy" src={item.image.url} alt="" /></center>
		<p class="student-name">Go to my Github</p>
	</article></a>
{/each}
```

Nu dat ik wist hoe ik bij de data terecht kon komen plaatsde ik het in een for each loop die speciaal gebouwd is met de framework sveltkit. Sveltkit heeft namelijk zijn eigen manier van for each loops. Door de documentatie van svelkit te lezen waarin word uitgelegd hoe je een for each loop kon bouwen is mij dit gelukt.

## Integreren
We hebben ons project een live url gegeven dmv vercel. 

https://your-tribe-for-life-squad-page-dnmq85k63-davidvboxt.vercel.app/

## Testen

We hebben een lighthouse test uitgevoerd op basis van toegankelijkheid. Hieruit kwam een score van 96.

<img width="380" alt="Schermafbeelding 2023-09-22 om 13 42 08" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/112861069/f0f940e2-6062-4671-80c7-400a508659ef">

Verder hebben wij een performance test gedaan, hieruit kwam een score van 94. 

<img width="521" alt="Schermafbeelding 2023-09-22 om 13 43 55" src="https://github.com/Davidvboxt/your-tribe-for-life-squad-page/assets/112861069/9db5298c-e816-48a7-83c0-89c5a8c5e333">

Als laatst hebben wij gekeken of de website responsive is. Dit is zeker het geval, de website is te zien op mobile, tablet en desktop. 




