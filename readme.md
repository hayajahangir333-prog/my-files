download node js
installation node js
check version node -v
npm install tailwindcss @tailwindcss/cli.     run this
create src folder and create  2 folder index.html and index.css
@import "tailwindcss";paste this on index.css
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tailwind Test</title>

    <link href="../dist/output.css" rel="stylesheet">
</head>

<body class="bg-gray-100">

    <div class="min-h-screen flex items-center justify-center">
        <h1 class="text-5xl font-bold text-blue-600">
            Hello Tailwind!
        </h1>
    </div>

</body>
</html>run this code on index.html
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch    run this command