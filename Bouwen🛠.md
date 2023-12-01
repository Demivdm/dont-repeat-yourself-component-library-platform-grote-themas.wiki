```
<script>
   

    export let data;
    const tagId = 'clpl0vr7g16x10bvz5txuso4g';
    const headerFilterTag = data.tags.find(tag => tag.id === tagId);
  
    console.log(data)
    console.log(data.tags)

   
</script>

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


<style>

label{
    
    margin: .5em;
    padding: .5em;
  }
 
  .filter-menu input[type="checkbox"]{
    margin-left: 1em;
  }
.tag{
    font-size: 2rem;
    color: hotpink;
}
</style>

```

Ik heb ook geprobeerd om de tags op kleur te laten sorteren. de eerste stap hierin was de kleur inzichtelijk maken zodat ik kon zien of het op de juiste manier werd gesorteerd.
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

    
    
    // $ gebruikt de ..
    // sortedtags wordt aangemaakt. met hierin de header tags
    // de kleuren a en b worden vergeleken en krijgen een hexcode toegewezen
  $: sortedHeaderTags = headerFilterTags.sort((a, b) => {
    const colorA = a.kleur?.hex || '';
    const colorB = b.kleur?.hex || '';
    // hier wordt de vergeleken kleur teruggegeven
    return colorA.localeCompare(colorB);
  });

   
</script>

<!-- tags stond binnen werkvormen in de query en daarom werkte het niet -->
<!-- wanneer een werkvorm maar 1 tag had werd tags niet meer als array gezien en kan er geen for each doorheen loopen -->

  <div class="headerTags">
    
      <!-- {#each headerFilterTags as tag}
        <li><h2>{tag.titel}<input type="checkbox" /></h2></li>
      {/each} -->

      
      {#each sortedHeaderTags as tag}
      
        <h2 style={`border: 10px solid ${tag.kleur?.hex}`}><input type="checkbox" /> {tag.titel}</h2>
     
    {/each}
  </div>  
    
    <ul>
      <!-- {#each data.tags as tag}
        {#if !tagIds.includes(tag.id)}
          <li>{tag.titel}<input type="checkbox" /></li>
        {/if}
      {/each} -->
      {#each data.tags as tag}
      {#if !tagIds.includes(tag.id)}
        <li>{tag.titel}<input type="checkbox" /></li>
      {/if}
    {/each}
    </ul>
      
    
 


<style>

  .headerTags{
    display: flex;
    flex-direction: column;
   
   
  }
  ul > li{
    padding: .5em;
    margin-left: 1.5em;
  }

 
  ul input[type="checkbox"]{
    margin-left: 1em;
  }
@media (min-width: 800px){
  .headerTags{
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    width: 75vw;
  }
  ul{
    display: flex;
    
    width: 75vw;
  }
}
</style>

```