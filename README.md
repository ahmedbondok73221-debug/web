<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My index</title>
  <style>
    body {
      font-family: "Times New Roman", serif;
    }

    .intro {
      text-align: center;
      padding: 5px 0 42px;
    }

    .intro h1 {
      color: red;
      font: italic bold 46px Arial, sans-serif;
      margin: 20px 0 30px;
    }

    .intro h2 {
      font-size: 30px;
      margin: 0;
    }

    .intro p {
      font-size: 20px;
      margin: 0 8px;
    }

    hr {
      border: 0;
      border-top: 2px solid #bbb;
    }

    h2.tasks {
      text-decoration: underline;
      font-size: 30px;
      margin-top: 30px;
    }

    ul.tasks {
      list-style-type: square;
      font-size: 23px;
      font-weight: bold;
    }

    .second {
      color: red;
    }

    ol.nested {
      color: blue;
      list-style-type: lower-roman;
    }

    ul.deep {
      color: green;
      list-style-type: square;
      font-size: 20px;
    }

    a {
      color: #551a8b;
    }
  </style>
</head>
<body>
  <header class="intro">
    <h1>This my First website</h1>
    <h2>this text is bold with size 5 The standard Lorem Ipsum passage</h2>
    <p>
      "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod
      tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
      veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
      commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
      velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat
      cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id
      est laborum."
    </p>
  </header>

  <hr>

  <h2 class="tasks">TASKS</h2>

  <ul class="tasks">
    <li>first task</li>

    <li class="second">
      second task
      <ol class="nested">
        <li>
          nested item
          <ul class="deep">
            <li>nested item</li>
            <li>nested item</li>
          </ul>
        </li>
        <li>nested item</li>
      </ol>
    </li>

    <li>
      <u>third task==&gt;&gt;</u>
      <a href="page2.html">click here</a>
    </li>
  </ul>
</body>
</html>
