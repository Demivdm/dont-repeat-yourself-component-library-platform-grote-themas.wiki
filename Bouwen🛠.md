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