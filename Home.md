Welcome to the CIS166 wiki!
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
     "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
<head>
<meta charset="utf-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Form Response</title>

</head>

<body>

	<?php

	declare(strict_types=1);   /* required for assignment */

	//Retrieve string from post submission
/*	$COLOR = $_POST['color'];
	echo "Your favorite city is $COLOR.";


	if ($_POST['submit'])     //*   from class notes required syntax
	{ *process form*} 
	else 
	{*show form*}	*/  

								/*  $email = $_POST['email'];
								$subject = $_POST['subject'];
								$message = $_POST['message'];   */   
	
mail("ouremail@email.com", $subject, $message, "From:" . $email);
	
	while($age > $disp_age)  {
		echo $age++ . ',';
	}
	
	
	for($disp_age == $age)
	$age = $_POST['age'];
	
		while($age < $age++)
	
			
	
	
?>





<!-- example from class notes      
      function nameoffunc(array $list, int $ of, bool $arguments): float
        {
            
        }
-->

<br><br><br><br><br><br><br><br>


<form action="index.php" method="post">
  <input name="gender" type="radio" title="male" value="male" />
  <input name="gender" type="radio" title="female" value="female" />
  
  <input type="submit">
  
</form>

</body>
</html>




