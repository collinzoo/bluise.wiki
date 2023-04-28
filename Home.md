
<!DOCTYPE html>
<html>
  <head>
    <title>Convert Conversation to Mailto HTML Code</title>
  </head>
  <body>
    <h1>Collinzo</h1>
    <h1>Convert Conversation to Mailto HTML Code</h1>
    <form>
      <label for="email">Recipient Email Address:</label>
      <input type="email" id="email" name="email" required><br>

      <label for="subject">Subject Line:</label>
      <input type="text" id="subject" name="subject" required><br>

      <label for="body">Email Body:</label>
      <textarea id="body" name="body" rows="10" cols="50" required></textarea><br>

      <button type="button" onclick="generateHTML()">Generate HTML</button>
    </form>

    <div id="output"></div>

    <button id="copy-button" disabled>Copy Code</button>

  
  
  </body>
</html>
