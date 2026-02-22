<!DOCTYPE html>
<html>
<head>
    <title>Script Uploader</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh; /* Full screen height */
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
        }

        .container {
            text-align: center;
            background-color: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            width: 80%;
            max-width: 700px;
        }

        textarea {
            width: 100%;
            height: 300px;
            padding: 10px;
            font-family: monospace;
            font-size: 14px;
            border-radius: 5px;
            border: 1px solid #ccc;
            resize: vertical;
        }

        button {
            margin-top: 15px;
            padding: 10px 25px;
            font-size: 16px;
            border: none;
            border-radius: 5px;
            background-color: #007bff;
            color: #fff;
            cursor: pointer;
        }

        button:hover {
            background-color: #0056b3;
        }

        #rawSection {
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>Upload your local script</h2>

        <textarea id="scriptBox" placeholder="Paste your script here..."></textarea>

        <br>

        <button onclick="uploadScript()">Upload</button>

        <div id="rawSection" style="display:none;">
            <button onclick="openRawScript()">Raw Script</button>
        </div>
    </div>

    <script>
        let uploadedContent = "";

        function uploadScript() {
            const scriptText = document.getElementById("scriptBox").value;

            if (scriptText.trim() === "") {
                alert("Textbox is empty!");
                return;
            }

            uploadedContent = scriptText;
            document.getElementById("rawSection").style.display = "block";
            alert("Script uploaded successfully!");
        }

        function openRawScript() {
            const newWindow = window.open();
            newWindow.document.write("<pre>" + 
                uploadedContent
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;") + 
                "</pre>");
            newWindow.document.close();
        }
    </script>

</body>
</html>
