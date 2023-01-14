<?php
 include('nav.php'); 
session_start();
 include('profcookie.php');
 $me=mysqli_real_escape_string($conn,$profile[0][User]);
$sender= mysqli_real_escape_string($conn,$_GET['Sender']); 
$_SESSION['Sender']= $_GET['Sender'];
 $sql="SELECT * FROM Conversations WHERE Sender='$sender'AND Receiver='$me'ORDER BY Time ASC";
$row=mysqli_query($conn,$sql);
 $result=mysqli_fetch_all($row,MYSQLI_ASSOC);
$sql="select Pic from loginform where User='$sender'";
$row=mysqli_query($conn,$sql);
$pic=mysqli_fetch_all($row,MYSQLI_ASSOC);
?>
<html> 
 <p> <p> <div style="text-align:center;">
<h2>Your conversation with <?php print_r($result[0]['Sender']);?> </h2>
<p>
<p>
<image src="Pics/<?php print_r($profile[0]['Pic']);?>" style="width:120px;height:140px;border-radius:40px;" ><image src="Pics/<?php print_r($pic[0][Pic]);?>" style=" width:120px;height:140px;border-radius:40px;">
</div>
<table>
<tr><td style="width:510px;height:850px;">
<iframe src="withconversation.php" style="width:100%;height:100%;border:0px;" >
</iframe></td><td style="width:510px;height:850px;" >
<iframe src="miconversation.php" style="height:100%;width:100%; border:0px; " >
</iframe></td></tr></table>
<?php?>
</div>
<?php
?>
</div> 
<form method="POST">
<input type="hidden"name="sender"value="<?php print_r($profile[0][User]);?>"> 
<input type="hidden"name="receiver"value="<?php echo$sender;?>"> 
<center><pre>
 <textarea style=" margin-bottom:-30px; border-radius:30px;font-size:27px;color:green;text-align:center;"cols="40"rows="3"name="msg"placeholder="Type Here..."></textarea> <input type="submit"name="reply"value="Send"style="background:red;color:white;width:150px;margin-bottom:-32px;height:80px;font-size:20px; border-radius:18px; "></form></pre>  <?php
if(isset($_POST['reply'])){
$rsender=mysqli_real_escape_string($conn,$_POST['sender']);
$sender_id=mysqli_real_escape_string($conn,$profile[0][Id]);
 $receiver=mysqli_real_escape_string($conn,$_POST['receiver']);
 $msg=mysqli_real_escape_string($conn,$_POST['msg']);
$s="INSERT INTO Conversations(Message,Sender,Sender_id,Receiver)VALUES('$msg','$rsender','$sender_id','$receiver')";
 $row=mysqli_query($conn,$s);
if($row){?>
 <div style="color:green;">
<?php echo"Your message has been sent successfully";?>
</div>
<?php
$me=$profile[0][User];
$sql="delete from Conversations where Message='Hi there...its me and I have added you as my new friend ' and Sender='$receiver'";
if(mysqli_query($conn,$sql)){
$sql="insert into Notifications(Notification,Receiver,Sender)values('$me has accepted your friend request,you can now go to your inbox and start chatting','$sender','$me');";
mysqli_query($conn,$sql);
}
}else{
  echo"Error";
}
 }
?>
</center>
</html>


