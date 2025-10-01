<script>
    let title = "";
    let body = "";
  
    async function notify() {
      let permission = Notification.permission;
  
      if (permission !== "granted") {
        permission = await Notification.requestPermission();
      }
  
      if (Notification.permission === "granted") {
        new Notification(title || "No title", {
          body: body || "No message",
        });
      }
    }
  </script>
  
  <div class="min-h-screen bg-green-800 flex flex-col py-10 px-4">
    <h1 class="text-5xl font-bold text-white border-b-4 border-green-400 pb-3 mb-8 font-roboto text-center">NOTIFICATION MAKER</h1>
  
    <div class="bg-white rounded-xl p-6 space-y-4">
      <input bind:value={title} placeholder="TITLE" class="w-full bg-green-50 font-roboto border-l-4 border-green-500 text-gray-700 rounded-md px-4 py-3"/>
  
      <textarea bind:value={body} rows="4" placeholder="BODY" class="w-full font-roboto bg-green-50 border-l-4 border-green-500 text-gray-700 rounded-md px-4 py-3"></textarea>
  
      <button on:click={notify} class="w-full bg-green-500 hover:bg-green-600 font-roboto  text-white font-semibold rounded-md px-4 py-3 transition duration-200">SHOW NOTIFICATION</button>
    </div>
  </div>
  