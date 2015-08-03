
<!DOCTYPE html>
<!--
To change this license header, choose License Headers in Project Properties.
To change this template file, choose Tools | Templates
and open the template in the editor.
-->
<html>
    <head>
        <title>
            TIDRAPPORTING
        </title>
        <meta charset="UTF-8">
        <meta content="width=device-width, initial-scale=1.0" name="viewport">
        <link href="styles.css" rel="stylesheet">
        <script src="tidrapport.js"></script>
        <!--[if lt IE 9]>
        <script src="https://cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.2/html5shiv.js"></script>
        <![endif]-->
    </head>
    <body>
        <header></header>
        <nav class="col-3">
            <img alt="logo" id="logo" src="logo.png">
            <ul>
                <li>
                    <a href='#' id="TIDSRAPPORTING" onclick=
                    "display(this.id)"><span>TIDSRAPPORTING</span><span id=
                    "tr_icon"></span></a>
                </li>
                <li>
                    <a href='#' id="HISTORIK" onclick=
                    "display(this.id)"><span>HISTORIK</span><span id=
                    "his_icon"></span></a>
                </li>
                <li>
                    <a href='#' id="PROJEKT" onclick=
                    "display(this.id)"><span>PROJEKT</span><span id=
                    "prk_icon"></span></a>
                </li>
                <li>
                    <a href='#' id="AKTIVITER" onclick=
                    "display(this.id)"><span>AKTIVITER</span><span id=
                    "akt_icon"></span></a>
                </li>
                <li>
                    <a href='#' id="PERSONAL" onclick=
                    "display(this.id)"><span>PERSONAL</span><span id=
                    "pers_icon"></span></a>
                </li>
                <li>
                    <a class="loggaut" href='#' onclick=
                    "display(this.id)"><span>LOGGAUT</span><span id=
                    "logut_icon"></span></a>
                </li>
            </ul>
        </nav>
        <section class="col-6" id="sec"></section>        
    </body>
</html>