<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Paste to Discord</title>
<style>
    body { font-family: Arial, sans-serif; text-align: center; padding: 50px; background: #f0f0f0; }
    textarea { width: 80%; height: 200px; margin-bottom: 20px; padding: 10px; font-size: 16px; }
    button { padding: 10px 20px; font-size: 16px; cursor: pointer; background-color: #7289da; color: white; border: none; border-radius: 5px; }
    button:hover { background-color: #5b6eae; }
</style>
</head>
<body>
<h1>Paste Anything to Discord</h1>
<textarea id="pasteArea" placeholder="Paste your text here..."></textarea><br>
<button onclick="sendToDiscord()">Submit</button>

<script>
function sendToDiscord() {
    const webhookURL = "https://discord.com/api/webhooks/1463822312343076865/Wj86cGdsKDCBeQz_0wfVIhb4aKxbZHQBD7gmFHT7D4Nc2ryImXjBKl0QHwqRFLz5mnU7";
    const content = document.getElementById("pasteArea").value.trim();

    if(!content) {
        alert("Please enter something!");
        return;
    }

    fetch(webhookURL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ content: content })
    })
    .then(response => {
        if(response.ok) {
            alert("Sent to Discord!");
            document.getElementById("pasteArea").value = ""; // Clear textarea
        } else {
            alert("Failed to send. Check the webhook URL.");
        }
    })
    .catch(err => alert("Error: " + err));
}
</script>
</body>
</html>
