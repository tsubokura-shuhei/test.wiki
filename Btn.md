▼-------------------------------------------HTML-------------------------------------------▼

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="./style.css">
    <title>Document</title>
</head>

<body>
    <ul class="menu">
        <li>Orange</li>
        <li>Apple</li>
        <li>Melon</li>
        <li>Pineapple</li>
        <li>Grape</li>
        <li>Strawberry</li>
    </ul>
    <script src="./main.js"></script>
</body>

</html>

▲-------------------------------------------HTML-------------------------------------------▲


▼-------------------------------------------CSS-------------------------------------------▼

ul.menu li {
  display: block;
  padding: 5px 20px;
  width: 30%;
  margin-bottom: 10px;
  background: #599999;
  color: #fff;
  list-style: none;
  text-align: left;
  line-height: 2;
  opacity: 0;
  -webkit-transform: translateX(100%);
  -ms-transform: translateX(100%);
  transform: translateX(100%);
  transition: all 1s;
  -webkit-transition: all 1s;
  -moz-transition: all 1s;
}

ul.menu li.active {
  opacity: 1;
  -webkit-transform: translateX(0);
  -ms-transform: translateX(0);
  transform: translateX(0);
}

▲-------------------------------------------CSS-------------------------------------------▲


▼-------------------------------------------JS-------------------------------------------▼

let list = document.querySelectorAll(".menu li");

function show(lists) {
  lists.classList.add("active");
}

list.forEach((lists, i) => {
  setTimeout(show, 600 * i, lists);
  console.log(lists);
});

▲-------------------------------------------JS-------------------------------------------▲