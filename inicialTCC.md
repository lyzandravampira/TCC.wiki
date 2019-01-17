<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8"> 
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
       
        <style> 
            body {
                margin:0px;
                padding:0px;
            }
        
            .background-pagina{
              z-index:-1;
              float:left;
              position:fixed;
              width:100%;
              height:1000px;
              top: 0px;
              background:url("https://i.imgur.com/cbbaSJ3.png") no-repeat;
              background-size:100% 100%;
            }

             .nomeCima { 
                text-align: justify;
                font-size:65px;
                font-family:'Secular One', sans-serif;
                color:  #FFA500;
                text-shadow: 6px 6px 6px #000000;
                line-height: 250px;
                margin-left: 20%;
                width: 70%;
            }
            .nomeBaixo{
                text-align: justify;
                font-size:14px;
                font-family:'Secular One', sans-serif;
                color:  #000000;
                line-height:30px;
                margin-left:21%;
                width: 60%;
            }

            article{
              font:bold 18px 'Crimson Text', serif;
              font-style:normal;
              color:#2F4F4F;
              text-align:center;
              box-shadow:0px 0px 7px #000000;
              -moz-box-shadow:0px 0px 7px #000000;
              -webkit-box-shadow:0px 0px 7px #000000;
              border-radius:20px 20px 20px 20px;
              -moz-border-radius:20px 20px 20px 20px;
              -webkit-border-radius:20px 20px 20px 20px;
              float:left;
              width:60%;
              height:60%;
              margin-top:100px;
              margin-left:20%;
              background-color:#B0C4DE;
              border-radius:10px;
              padding:20px;
              margin-bottom: 20%;
            }

            .circular-menu {
          position: fixed;
          bottom: 1em;
          right: 1em;
        }

        .circular-menu .floating-btn {
          display: block;
          width: 3.5em;
          height: 3.5em;
          border-radius: 50%;
          background-color: hsl(4, 98%, 60%);
          box-shadow: 0 2px 5px 0 hsla(0, 0%, 0%, .26);  
          color: hsl(0, 0%, 100%);
          text-align: center;
          line-height: 3.9;
          cursor: pointer;
          outline: 0;
        }

        .circular-menu.active .floating-btn {
          box-shadow: inset 0 0 3px hsla(0, 0%, 0%, .3);
        }

        .circular-menu .floating-btn:active {
          box-shadow: 0 4px 8px 0 hsla(0, 0%, 0%, .4);
        }

        .circular-menu .floating-btn i {
          font-size: 1.3em;
          transition: transform .2s;  
        }

        .circular-menu.active .floating-btn i {
          transform: rotate(-45deg);
        }

        .circular-menu:after {
          display: block;
          content: ' ';
          width: 3.5em;
          height: 3.5em;
          border-radius: 50%;
          position: absolute;
          top: 0;
          right: 0;
          z-index: -2;
          background-color: hsl(4, 98%, 60%);
          transition: all .3s ease;
        }

        .circular-menu.active:after {
          transform: scale3d(5.5, 5.5, 1);
          transition-timing-function: cubic-bezier(.68, 1.55, .265, 1);
        }

        .circular-menu .items-wrapper {
          padding: 0;
          margin: 0;
        }

        .circular-menu .menu-item {
          position: absolute;
          top: .2em;
          right: .2em;
          z-index: -1;
          display: block;
          text-decoration: none;
          color: hsl(0, 0%, 100%);
          font-size: 1em;
          width: 3em;
          height: 3em;
          border-radius: 50%;
          text-align: center;
          line-height: 3;
          background-color: hsla(0,0%,0%,.1);
          transition: transform .3s ease, background .2s ease;
        }

        .circular-menu .menu-item:hover {
          background-color: hsla(0,0%,0%,.3);
        }

        .circular-menu.active .menu-item {
          transition-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .circular-menu.active .menu-item:nth-child(1) {
          transform: translate3d(1em,-7em,0);
        }

        .circular-menu.active .menu-item:nth-child(2) {
          transform: translate3d(-3.5em,-6.3em,0);
        }

        .circular-menu.active .menu-item:nth-child(3) {
          transform: translate3d(-6.5em,-3.2em,0);
        }

        .circular-menu.active .menu-item:nth-child(4) {
          transform: translate3d(-7em,1em,0);
        }

        /**
         * The other theme for this menu
         */

        .circular-menu.circular-menu-left {
          right: auto; 
          left: 1em;
        }

        .circular-menu.circular-menu-left .floating-btn {
          background-color: hsl(217, 89%, 61%);
        }

        .circular-menu.circular-menu-left:after {
          background-color: hsl(217, 89%, 61%);
        }

        .circular-menu.circular-menu-left.active .floating-btn i {
          transform: rotate(90deg);
        }

        .circular-menu.circular-menu-left.active .menu-item:nth-child(1) {
          transform: translate3d(-1em,-7em,0);
        }

        .circular-menu.circular-menu-left.active .menu-item:nth-child(2) {
          transform: translate3d(3.5em,-6.3em,0);
        }

        .circular-menu.circular-menu-left.active .menu-item:nth-child(3) {
          transform: translate3d(6.5em,-3.2em,0);
        }

        .circular-menu.circular-menu-left.active .menu-item:nth-child(4) {
          transform: translate3d(7em,1em,0);
        }
             
      </style>
    </head>

    
      <body>


      <div class="background-pagina">


        <!--bagkground-->
      </div>

       <section class="nomeCima">

            <h1>Transporte Escolar</h1> 
            
        </section>
        


        <div id="circularMenu1" class="circular-menu circular-menu-left active">

                  <a class="floating-btn" onclick="document.getElementById('circularMenu1').classList.toggle('active');">
                    <i class="fa fa-bars"></i>
                  </a>

                  <menu class="items-wrapper">
                    <a href="" class="menu-item fa">&#xf1fe;</a>
                    <a href="" class="menu-item fa">&crarr;</a>
                  </menu>

                </div>



        <section class="nomeBaixo">

            <h2>      O Ministério da Educação através do FNDE – Fundo Nacional de Desenvolvimento da Educação executa dois programas voltados ao transporte dos estudantes: o Programa Nacional de Transporte Escolar (PNTE) e o Programa Nacional de Apoio ao Transporte do Escolar (Pnate).12</h2>
            <h2>      No momento em que os Municípios discutem o comprometimento crescente das receitas com a manutenção e o desenvolvimento do ensino, é conveniente uma análise do âmbito de sua atuação, especialmente quanto ao transporte escolar.</h2>
            
        </section>

      <article>
        <h1>SEU TRANSPORTE ESCOLAR ESTÁ EM DIAS?</h1>
        <h2>Ajude-nos votando</h2>
          <form action="formAction.php" method="post">
            <p>
                <select name="cidades">
                    <option>Selecione a cidade</option>
                    <option value="1">Macau</option>
                    <option value="2">Guamare</option>
                    <option value="3">Alto do Rodrigues</option>
                </select>
                <input type="submit" value="Submit me!" />
            </p>
          </form>

      </article>   
    </body>
</html>