# Bouwen

Hier ben ik begonnen met het opslaan van de tag id's die een header tag moesten worden.

```js
<script>
   

    export let data;
    const tagId = 'clpl0vr7g16x10bvz5txuso4g';
    const headerFilterTag = data.tags.find(tag => tag.id === tagId);
  
    console.log(data)
    console.log(data.tags)

   
</script>
```

Toen ben ik verder gegaan met het ophalen van de tags als header tag en daarnaast heb ik een if statement geschreven voor als de tag geen header tag is.
```js

<!-- tags stond binnen werkvormen in de query en daarom werkte het niet -->
<!-- wanneer een werkvorm maar 1 tag had werd tags niet meer als array gezien en kan er geen for each doorheen loopen -->

  <div class="tag">
    <ul>
    {#if headerFilterTag}
      <li><h2>{headerFilterTag.titel}<input type="checkbox" /></h2></li>
    {/if}
    {#each data.tags as tag}
      {#if tag.id !== tagId}
        <li>{tag.titel}</li>
      {/if}
    {/each}
  </ul>
  </div>


```
Waar het hierbij mis ging is dat de checkboxes niet gebind zijn waardoor ze niet kunnen worden opgehaald of over componenten heen werken.

Ik heb het eerste probleem even geparkeerd en ben verder gegaan met het sorteren van de tags op kleur. De eerste stap hierin was de kleur inzichtelijk maken zodat ik kon zien of het op de juiste manier werd gesorteerd.
```
<script>
   

    export let data;
    // de tags id's van de tags die in een header worden veranderd
    const tagIds = ['clpl0vr7g16x10bvz5txuso4g' , 'clpl0rq3814cl0bvzawxbkmtm', 'clpldj1qq2d5r0bw483xnvoyh', 'clpldjitj6nx10bw03rhqup1v'];
    
    // in dit variabel zitten de tags overeenkomen met een specifiek id. 
    // the filter() is een methode
    // de => opent een functie
    // includes() is een methode
    const headerFilterTags = data.tags.filter(tag => tagIds.includes(tag.id));
  
    console.log(data)
    console.log(data.tags)

    
    
    // $ is een globaal variabele.
    // sortedtags wordt aangemaakt. met hierin de header tags
    // de kleuren a en b worden vergeleken en krijgen een hexcode toegewezen
  $: sortedHeaderTags = headerFilterTags.sort((a, b) => {
    const colorA = a.kleur?.hex || '';
    const colorB = b.kleur?.hex || '';
    // hier wordt de vergeleken kleur teruggegeven
    return colorA.localeCompare(colorB);
  });

   
</script>
```