<!DOCTYPE html>
<html>
<head>
<script src="jquery-2.2.3.min.js"></script>
<script type="text/javascript" language="JavaScript" >
function dblookup()
{
/*set conn=Server.CreateObject("ADODB.Connection")
conn.Provider="Microsoft.Jet.OLEDB.4.0"
conn.Open(Server.Mappath("/db/northwind.mdb"))
set rs = Server.CreateObject("ADODB.recordset")
rs.Open "SELECT Companyname, Contactname FROM Customers", conn
str=rs.GetString(,,"</td><td>","</td></tr><tr><td>"," ")*/
 
 var myConnect = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=H:\\uploader.mdb"; 

    var ConnectObj = new ActiveXObject("ADODB.Connection");
    var RS = new ActiveXObject("ADODB.Recordset");
    var sql="SELECT * FROM USTA WHERE Age='3'";

    //ConnectObj.Open (myConnect);
    //RS.Open(sql,ConnectObj,adOpenForwardOnly,adLockReadOnly,adCmdText);
	RS.Open(myConnect,sql,"ConnectObj");
	str=RS.GetString(,,"</td><td>","</td></tr><tr><td>"," ")
    var fieldCount = RS.Fields.Count;
    alert("Field Count" + fieldCount);    
    RS.Close();
    ConnectObj.Close();
}
</script>
</Head>
<style>
#header {
	background:#87CEFA;
	border-bottom: double 3px #000;
	border-left: solid 1px #000;
	border-right: solid 1px #000;
	border-top: solid 1px #000;
	font: italic normal 50% 'Thoma', Times, serif;
	letter-spacing: 0.2em;
	margin: 0;
	padding: 8px 4px 8px 60px;
}

body
{
	background-color:white;
	margin:80px 80px 100px 100px;
}
</style>


<div id="header">
<h1>Claims database</h1>

</div>
<h4>Search Type</h4>

<div id = "data">
<form id = "person">  

        OI Type: <input id = "OI Type" name = "OI Type" type = "text"> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;  Security Type: <input id = "Security Type" name = "Security Type" type = "text">     
<br>
       
<br>
        CUSIP:&nbsp;&nbsp;&nbsp;<input id = "CUSIP" name = "CUSIP" type = "text"> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; P/R:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<input id = "P/R" name = "P/R" type = "text">
<br>
       
<br>
        Age:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<input id = "Age" name = "Age" type = "text">
<br>
</div id = "data">
</form id = "person">     
<br>
  <input id="Search" type="Button" value = "Search" onclick = "dblookup()">
</form>

<h3>Details</h3>
<div id = "tab">
        <table id = "list" cellspacing = "0px" cellpadding = "20px" text-align = "center">
            <thead>
                <tr>
                    <td>Entity</td>
                    <td>OI Type</td>
                    <td>Security Type</td>
                    <td>Depository</td>
                    <td>OI #</td>
                    <td>CASS #</td>
                    <td>Customer</td>
                    <td>Name</td>
                    <td>Effective Date</td>
                    <td>OI Date</td>
                    <td>CUSIP</td>
                    <td>Current Money</td>
                    <td>P/R</td>
                    <td>Status1</td>
                    <td>Age</td>
                    <td>Tran Date</td>
                    <td>Tran #</td>
                    <td>Settlement </td>
                    <td>Date</td>
                    <td>Assigned To</td>
                    <td>Last Update</td>
                    <td>AgeBracket</td>
                    <td>Status</td>
                    <td>Comments</td>
                    <td>Sysstatus</td>

                </tr>
            </thead>

            <tbody>

            </tbody>
        </table>
</div>
</script>

<table border="1" width="100%">
   <tr>
     <td><script>Response.Write(str)</script></td>
   </tr>
</table>

<script>
rs.close
conn.close
set rs = Nothing
set conn = Nothing
</script>
</body>
</html>

        

