<script lang="ts">
  export let startButtonClicked: boolean;
</script>

<div class="flex flex-col items-center justify-center min-h-screen px-4">
  <!-- Top Row: Text -->
  <div>
    <p
      class="font-sans text-md md:text-2xl text-center font-bold text-gray-900 dark:text-gray-200 p-6 mx-4 md:mx-32"
    >
      Let's Meet - Hi, I am Abhishek. And You are? :)
      
    </p>
  </div>

  <!-- Bottom Row: Start Button -->
  <div>
    <div class="flex items-center justify-center">
      <button
        on:click={() => (startButtonClicked = true)}
        class="px-8 py-1 bg-red-500 text-white text-lg md:text-2xl rounded-lg hover:bg-red-700 transition hover:scale-125"
      >
        Start
      </button>
    </div>
  </div>
</div>

<style>
  /* Dark mode transition on link is slower than the rest of the text for some reason, so just disable it so its not noticeable */
  a {
    transition: none;
  }
</style>
