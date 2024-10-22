
<?php 
#Inclusão da aba com a conexão
include("config.php");

#Conectividade e verificação dos dados passados
if(isset($_POST['email']) || isset($_POST['senha'])) {
   
    #Verificação de Preenchimento
    if(strlen($_POST['email']) == 0) {
        echo "Preencha seu e-mail";
    } else if (strlen($_POST['senha']) == 0) {
        echo "Preencha sua senha";
    } else {
        
        #Mantém o banco seguro
        $email = $mysqli->real_escape_string($_POST['email']);
        $senha = $mysqli->real_escape_string($_POST['senha']);

        $sql_code ="SELECT * FROM cadastro WHERE email = '$email' AND senha = '$senha' ";
        #Verificação de Erro
        $sql_query = $mysqli->query($sql_code) or die("Falha na execução do código SQL: ". $mysqli->error);

        $quantidade = $sql_query->num_rows;
       

        if($quantidade == 1) {

            $usuario = $sql_query->fetch_assoc();
             #Transferência de Página
            if(!isset($_SESSION)){
                session_start();
            }
            $_SESSION['id'] = $usuario['id'];
            $_SESSION['nome'] = $usuario['nome'];

            header("Location: painel.php");

        } else{
            echo "Falha ao logar! E-mail ou Senha Incorretos";
        }
    }
}

?>


<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="./css-bootstrap/bootstrap.min.css">

    <link rel="stylesheet" href="./style/reset.css">
    <link rel="stylesheet" href="./style/style.css">
    <link rel="stylesheet" href="./style/login.css">
    <title>Login</title>
</head>
<body class="container-fluid">

  <div class="row align-items-center">
    <div class="conteudo col-sm-6 col-xl-9">
    </div>

    <form action = "" method= "POST" class="col-sm-6 col-xl-3 py-5 px-4 d-flex flex-column">
      <h2 class="h2 mb-4 text-center">Login</h2>
  
      <div class="form-group">
        <label for="exampleInputEmail1" class="mb-2 h5">E-mail</label>
        <input type="email" name="email" class="form-control custom-input padding-1rem py-4" id="exampleInputEmail1" aria-describedby="emailHelp" placeholder="Digite seu email aqui">
      </div>
  
      <div class="form-group">
        <label for="exampleInputPassword1" class="mb-2 h5">Senha</label>
        <input type="password" name= "senha" class="form-control custom-input py-4" id="exampleInputPassword1" 
        placeholder="Digite sua senha aqui">
      </div>
  
      <div class="custom-control custom-checkbox">
        <input type="checkbox" class="custom-control-input" id="customCheck1">
        <label class="custom-control-label" for="customCheck1">lembrar de mim</label>
      </div>
      
      <button type="submit" class="btn btn-warning btn-block border-0 btn-lg">Acessar</button>
  
      <a href="#" class="d-block text-center text-white">Esqueci minha senha</a>
    </form>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    
  <script src="./js-bootstrap/bootstrap.min.js"></script>
</body>
</html>

