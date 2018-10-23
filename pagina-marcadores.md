<!DOCTYPE html>
<html>
    <head>
    	<meta charset="utf-8"> 

    	<style type="text/css">
 			body{
 				margin:0px;
 				padding:0px;
 				
 			}

    		 .demo-1 h1{
    			color:#FFD700;
    		}



    	.background-pagina{
          z-index:-1;
          float:left;
          position:fixed;
          width:100%;
          height:1000px;
          background:url(https://i.imgur.com/cbbaSJ3.png) no-repeat;
          background-size:100% 100%;


        }

        .demo-1{
          float:left;
          margin-left:35%;
          width:30%;
          margin-top:260px;
          background-color:#FFF;
          border-radius:20px;
          padding:20px;

        }


        .i2Style{
			font:bold 18px 'Crimson Text', serif;
			font-style:normal;
			color:#000000;
			background:#778899;
			border:0px solid #ffffff;
			text-shadow:-1px 1px 0px #fff;
			box-shadow:0px 0px 7px #000000;
			-moz-box-shadow:0px 0px 7px #000000;
			-webkit-box-shadow:0px 0px 7px #000000;
			border-radius:20px 20px 20px 20px;
			-moz-border-radius:20px 20px 20px 20px;
			-webkit-border-radius:20px 20px 20px 20px;
			width:101px;
			padding:5px 10px;
			cursor:pointer;
			transition:all 0.5s;
		}

		.demo-1 p{
			font-size:20px;
		}
		.demo-1 h1{
		font-family: 'Oswald', sans-serif;
		}
		[class=i2Style]:hover{
			background-color:#00BFFF;
		}

		
    	</style>

    	
    </head>


  <body>


  	<div class="background-pagina">
    <!--bagkground-->
   </div>
  	<ul class= demo-1>
  	
  	  <h1>Marque seu turno:</h1>
  	  <form action="form-action.php" method="post">
            <p>
                <input type="radio" name="INFO[]" value="mat"/>Matutino
                <input type="radio" name="INFO[]" value="vesp"/> Vespertino
                <input type="radio" name="INFO[]" value="not"/> Noturno
               </p>
	            <p>
	    		 <input type="button" class=i2Style value="Enviar" />
			</p>
	      </form>    

     <h1>Houve transporte hoje?</h1>

		<form action="form-action.php" method="post">
            <p>
                <input type="radio" name="INFO[]" value="sim"/>Sim
                <input type="radio" name="INFO[]" value="nao"/> Não
               </p>
	            <p>
	           <input type="button" class=i2Style value="Enviar" />
	           </p>
	  
		    </form>    
		<h1>Houve Justificativa da prefeitura?</h1>
	
	 		<form action="form-action.php" method="post">
	            <p>
	                <input type="radio" name="INFO[]" value="sim"/>Sim
	                <input type="radio" name="INFO[]" value="nao"/>Não 
	                <input type="radio" name="INFO[]" value="bus"/>Ônibus quebrou 
	                <input type="radio" name="INFO[]" value="outro"/>Outros
	               </p>
		            <p>
		           <input type="button" class=i2Style value="Enviar" />
		           </p>
		       </form>
		       

			</ul>
			
		
  </body>

  </html>