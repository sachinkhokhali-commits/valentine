<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine Proposal</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Proposal Screen -->
    <div id="proposalScreen" class="screen active">
        <div class="container">
            <h1 id="questionText">Will you be my Valentine?</h1>
            <div class="button-container">
                <button id="yesBtn" class="yes-btn">YES</button>
                <button id="noBtn" class="no-btn">NO</button>
            </div>
        </div>
    </div>

    <!-- Congratulations Screen -->
    <div id="congratsScreen" class="screen">
        <div class="congrats-container">
            <h1>Congratulations! Now you are mine ❤️</h1>
            <div id="fireworksContainer"></div>
            <button id="resetBtn" class="reset-btn">Start Over</button>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
