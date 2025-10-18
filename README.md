
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Windows Update</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: #003087;
            color: white;
            font-family: 'Courier New', monospace;
            overflow: hidden;
        }
        .update-screen {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
        }
        .logo {
            font-size: 24px;
            margin-bottom: 20px;
        }
        .progress-bar {
            width: 300px;
            height: 20px;
            background: #fff;
            border: 1px solid #000;
            margin: 20px auto;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            background: #00ff00;
            width: 0%;
            transition: width 0.1s linear;
        }
        .status {
            font-size: 14px;
            margin-top: 10px;
        }
        .bsod {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #0000AA;
            color: white;
            font-family: 'Lucida Console', monospace;
            padding: 20px;
            box-sizing: border-box;
            display: none;
        }
        .bsod h1 {
            font-size: 24px;
            margin: 0;
        }
        .error-code {
            font-size: 12px;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="update-screen" id="updateScreen">
        <div class="logo">Windows Update</div>
        <div class="status" id="percentText">Configuring updates: 0%</div>
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill"></div>
        </div>
        <div class="status" id="statusText">Getting Windows ready for use. Please wait.</div>
    </div>

    <div class="bsod" id="bsodScreen">
        <h1>A problem has been detected and Windows has been shut down to prevent damage to your computer.</h1>
        <p>DRIVER_IRQL_NOT_LESS_OR_EQUAL</p>
        <div class="error-code">
            *** STOP: 0x000000D1 (0x0000000C, 0x00000002, 0x00000000, 0xF86B5A89)<br><br>
            <a href="#" style="color: yellow;">Technical Information:</a><br><br>
            *** STOP: 0x000000D1 (0x0000000C, 0x00000002, 0x00000000, 0xF86B5A89)<br><br>
            Press any key to restart...
        </div>
    </div>

    <script>
        let progress = 0;
        let interval = null;
        const statuses = [
            "Installing updates...",
            "Getting Windows ready for use...",
            "Configuring settings...",
            "Almost done...",
            "Please do not turn off your computer."
        ];
        let statusIndex = 0;

        function startUpdate() {
            progress = 0;
            statusIndex = 0;
            document.getElementById('progressFill').style.width = '0%';
            document.getElementById('percentText').textContent = 'Configuring updates: 0%';
            document.getElementById('statusText').textContent = statuses[0];
            document.getElementById('updateScreen').style.display = 'block';
            document.getElementById('bsodScreen').style.display = 'none';

            clearInterval(interval);
            interval = setInterval(() => {
                progress += Math.random() * 2 + 0.5; // Random increment between 0.5% and 2.5%
                if (progress > 100) progress = 100;

                document.getElementById('progressFill').style.width = progress + '%';
                document.getElementById('percentText').textContent = `Configuring updates: ${Math.floor(progress)}%`;
                document.getElementById('statusText').textContent = statuses[statusIndex % statuses.length];

                if (progress >= 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        document.getElementById('updateScreen').style.display = 'none';
                        document.getElementById('bsodScreen').style.display = 'block';
                    }, 2000);
                }

                statusIndex++;
            }, 500);
        }

        // Initial start
        startUpdate();

        // Handle keypress
        document.addEventListener('keydown', (e) => {
            if (document.getElementById('updateScreen').style.display !== 'none') {
                if (e.key === 'Enter') {
                    clearInterval(interval);
                    document.getElementById('updateScreen').style.display = 'none';
                    document.getElementById('bsodScreen').style.display = 'block';
                }
            } else {
                startUpdate(); // Restart update on any key when BSOD is visible
            }
        });
    </script>
</body>
</html>
