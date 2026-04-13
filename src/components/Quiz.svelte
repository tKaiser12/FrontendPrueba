<script>
  import { fade } from 'svelte/transition';

  let inputName = '';
  let finalMessage = '';
  let showMessage = false;

  function handleKeyDown(event) {
    if (event.key === 'Enter') {
      processInput();
    }
  }

  function processInput() {
    const cleanName = inputName.trim().toLowerCase();
    
    if (cleanName === 'sauscedo') {
      finalMessage = 'Ya lo sabíamos';
      showMessage = true;
    } else if (cleanName === 'ticona') {
      finalMessage = 'Felicidades eres muy inteligente';
      showMessage = true;
    } else {
      finalMessage = 'Intenta con otro nombre...';
      showMessage = true;
    }
  }
</script>

<main class="quiz-container">
  <h1 class="header-text">¿Quién es el más crack de la escuadra?</h1>
  
  <div class="input-group">
    <input 
      type="text" 
      bind:value={inputName} 
      on:keydown={handleKeyDown}
      placeholder="Escribe el nombre y presiona Enter..."
      class="styled-input"
    />
  </div>

  {#if showMessage}
    <div transition:fade={{ duration: 400 }} class="message-box">
      <p class="response-text">{finalMessage}</p>
    </div>
  {/if}
</main>

<style>
  :global(body) {
    background-color: #0f172a;
    color: #f8fafc;
    font-family: 'Inter', system-ui, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
  }

  .quiz-container {
    text-align: center;
    background: #1e293b;
    padding: 3rem;
    border-radius: 1rem;
    box-shadow: 0 10px 25px rgba(0,0,0,0.3);
    max-width: 500px;
    width: 90%;
  }

  .header-text {
    color: #ef4444; /* Rojo solicitado */
    font-size: 1.8rem;
    margin-bottom: 2rem;
    font-weight: 800;
  }

  .input-group {
    margin-bottom: 2rem;
  }

  .styled-input {
    width: 100%;
    padding: 0.8rem 1rem;
    border-radius: 0.5rem;
    border: 2px solid #334155;
    background: #0f172a;
    color: white;
    font-size: 1.1rem;
    transition: border-color 0.3s;
  }

  .styled-input:focus {
    outline: none;
    border-color: #ef4444;
  }

  .message-box {
    margin-top: 1.5rem;
    padding: 1rem;
    border-radius: 0.5rem;
    background: rgba(239, 68, 68, 0.1);
    border-left: 4px solid #ef4444;
  }

  .response-text {
    font-size: 1.2rem;
    font-weight: 600;
    color: #fca5a5;
  }
</style>
