DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Assam Teer Online Live Web</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f4; text-align: center; }
        .container { max-width: 600px; margin: 50px auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        h1 { color: #d32f2f; }
        .result-box { background: #e3f2fd; padding: 20px; margin: 20px 0; border-radius: 5px; }
        .result-number { font-size: 2em; font-weight: bold; color: #1565c0; }
        .date { color: #666; font-size: 0.9em; }
        .footer { margin-top: 20px; font-size: 0.8em; color: #888; }
    </style>
</head>
<body>

<div class="container">
    <h1>Assam Teer Live Results</h1>
    <p>Official Results Portal</p>

    <div class="result-box">
        <div class="date" id="currentDate">Loading Date...</div>
        <div class="result-number" id="resultNumber">---</div>
        <p>First Round</p>
    </div>

    <div class="result-box">
        <div class="result-number" id="resultNumber2">---</div>
        <p>Second Round</p>
    </div>

    <div class="footer">
        <p>Disclaimer: This is for informational purposes only.</p>
    </div>
</div>

<script>
    // In a real app, this would fetch data from your backend API
    // Example: fetch('/api/latest-result')
    
    // Mock Data for demonstration
    document.getElementById('currentDate').innerText = new Date().toLocaleDateString();
    document.getElementById('resultNumber').innerText = "234"; // Example Result
    document.getElementById('resultNumber2').innerText = "56";  // Example Result
</script>

</body>
</html>
