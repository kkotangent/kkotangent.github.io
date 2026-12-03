<script lang="ts">
  const sections = [
    { label: "about", href: "/about" },
    { label: "projects", href: "/projects" },
    { label: "blog", href: "/blog" }, 
    { label: "contact", href: "/contact" },
  ];
</script>

<svelte:head>
  <title>kotangent.dev</title>
  <meta
    name="description"
    content="the personal website of kotangent."
  />  
</svelte:head>

<main>
  <div class="content">
    <h1>kotangent.dev</h1>

    <nav>
      {#each sections as section}
        <a href={section.href}>{section.label}</a>
      {/each}
    </nav> 
  </div>
</main>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    background: #0c0d0e;
    color: #e5e5e5;
    font-family: system-ui, sans-serif;
  }

  main {
    display: grid;
    place-items: enter;
    padding: 2rem;

    background-image:
      linear-gradient(#ffffff08 1px, transparent 4px),
      linear-gradient(90deg, #ffffff08 1px, transparent 4px);
    
    background-size: 48px 48px;
  }

  .content {
    width: min(100%, 720px);
  }

  h1 {
    margin: 0 0 2rem;
    font-size: clamp(2.5rem, 8vw, 5rem);
    font-weight: 600;
    letter-spacing: -0.06em;
  }

  nav {
    display: flex; 
    flex-wrap: wrap;
    gap: 1.75rem;
  }

  a {
    color: #858585;
    font-size: 0.95rem;
    text-decoration: none;
    transition: color 150ms ease;
  }

  a:hover {
    color: #ffffff;
  }
</style>
