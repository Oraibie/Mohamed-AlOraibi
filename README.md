# Mohamed-AlOraibi
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Waving Robot</title>
    <style>
        /* CSS VARIABLES: Easy way to manage the color palette */
        :root {
            --robot-white: #ffffff;
            --robot-blue: #4a90e2;
            --robot-pink: #ff8fa3;
            --bg-color: #d9e9f7;
            --shadow: rgba(0, 0, 0, 0.1);
        }

        body {
            background-color: var(--bg-color);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            cursor: pointer; /* Suggests the user can click */
        }

        /* STAGE: Keeps the robot and shadow centered together */
        .stage {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* ROBOT MAIN: Controls the overall floating motion */
        .robot {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            animation: float 3s ease-in-out infinite;
        }

        /* HEAD: Uses border-radius to get that specific pill-shape */
        .head {
            width: 140px;
            height: 100px;
            background: var(--robot-white);
            border-radius: 60px 60px 35px 35px;
            position: relative;
            border-bottom: 5px solid #e0e6ed;
            z-index: 10;
            display: flex;
            justify-content: center;
            animation: tilt 6s ease-in-out infinite;
        }

        /* ANTENNA: Created using a small div and a circle pseudo-element */
        .antenna {
            width: 4px;
            height: 20px;
            background: var(--robot-blue);
            position: absolute;
            top: -18px;
        }

        .antenna::after {
            content: '';
            width: 12px;
            height: 12px;
            background: var(--robot-pink);
            border-radius: 50%;
            position: absolute;
            top: -10px;
            left: -4px;
            box-shadow: 0 0 10px var(--robot-pink); /* Glow effect */
        }

        /* EARS: The pink bar behind the head */
        .ears {
            width: 160px;
            height: 40px;
            background: var(--robot-pink);
            position: absolute;
            top: 35px;
            border-radius: 10px;
            z-index: -1;
        }

        /* EYES: Uses 'overflow: hidden' to hide the blinker when it moves up */
        .eye {
            width: 38px;
            height: 38px;
            background: var(--robot-blue);
            border-radius: 50%;
            position: relative;
            overflow: hidden; 
            margin: 30px 7px 0 7px;
        }

        /* BLINKER: A white block that slides down every few seconds */
        .eye::before {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            background: var(--robot-white);
            top: -100%;
            z-index: 2;
            animation: blink 5s infinite;
        }

        /* BODY: The main torso holding the screen */
        .body {
            width: 120px;
            height: 105px;
            background: var(--robot-white);
            border-radius: 25px;
            margin-top: 8px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            border-bottom: 5px solid #e0e6ed;
        }

        /* SCREEN: Displays the text message */
        .screen {
            width: 85px;
            height: 45px;
            border: 4px solid var(--robot-blue);
            border-radius: 12px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Courier New', monospace;
            font-size: 11px;
            font-weight: bold;
            color: var(--robot-blue);
        }

        /* ARMS: Positioned absolutely relative to the body */
        .arm {
            width: 22px;
            height: 55px;
            background: var(--robot-blue);
            position: absolute;
            top: 15px;
            border-radius: 15px;
            transform-origin: top center; /* Makes them swing from the shoulder */
        }

        .left-arm { left: -28px; transform: rotate(20deg); }
        .right-arm { 
            right: -28px; 
            transform: rotate(-20deg); 
            transition: 0.3s; 
        }

        /* INTERACTION: When the user clicks the stage, the right arm waves */
        .stage:active .right-arm {
            animation: wave 0.5s ease-in-out infinite;
        }

        /* LEGS: Simple rectangles with rounded bottoms */
        .legs { display: flex; gap: 25px; }
        .leg {
            width: 28px;
            height: 30px;
            background: var(--robot-blue);
            border-radius: 0 0 10px 10px;
        }

        /* SHADOW: Scales down as the robot floats up to simulate height */
        .shadow {
            width: 110px;
            height: 12px;
            background: var(--shadow);
            border-radius: 50%;
            margin-top: 30px;
            animation: shadowPulse 3s ease-in-out infinite;
        }

        /* ANIMATIONS KEYFRAMES */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        @keyframes shadowPulse {
            0%, 100% { transform: scale(1); opacity: 0.4; }
            50% { transform: scale(0.7); opacity: 0.1; }
        }

        @keyframes blink {
            0%, 96%, 100% { top: -100%; }
            98% { top: 0%; }
        }

        @keyframes wave {
            0%, 100% { transform: rotate(-20deg); }
            50% { transform: rotate(-120deg); }
        }

        @keyframes tilt {
            0%, 100% { transform: rotate(0deg); }
            50% { transform: rotate(3deg); }
        }
    </style>
</head>
<body>

    <div class="stage">
        <div class="robot">
            <div class="head">
                <div class="antenna"></div>
                <div class="ears"></div>
                <div class="eye"></div>
                <div class="eye"></div>
            </div>

            <div class="body">
                <div class="arm left-arm"></div>
                <div class="screen">HELLO! :c)</div>
                <div class="arm right-arm"></div>
            </div>

            <div class="legs">
                <div class="leg"></div>
                <div class="leg"></div>
            </div>
        </div>

        <div class="shadow"></div>
    </div>

</body>
</html>
