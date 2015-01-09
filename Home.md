<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
	<HEAD>
	<meta http-equiv="X-UA-Compatible" content="IE=Edge,IE7,IE8,IE9" />
	<meta name="Cache-Control" value="No-store">
	<META HTTP-EQUIV="PRAGMA" CONTENT="NO-CACHE"> 
		<TITLE> Password Information </TITLE>
	
	<link rel="stylesheet" type="text/css" href="/resources/trading/css/kotak_trading_style.css" /> 
	
	
	<SCRIPT type="text/javascript">
	//document.getElementById("tbdiv").style.visibility="visible";
	
//move_to_top();

function disButton()
{
	
	var pw1 = document.getElementById("pwd1").value;
	var pw2 = document.getElementById("pwd2").value;
	var pw3 = document.getElementById("pwd3").value;

	pw1 = LeftTrim(pw1);
	pw1 = RightTrim(pw1);

	pw2 = LeftTrim(pw2);
	pw2 = RightTrim(pw2);

	pw3 = LeftTrim(pw3);
	pw3 = RightTrim(pw3);

	document.getElementById("pwd1").value=pw1;
	document.getElementById("pwd2").value=pw2;
	document.getElementById("pwd3").value=pw3;

	if (checkpassword()==false)
		return;
		
	document.ChangeWebsitePassword.newpwd.value = document.ChangeWebsitePassword.newpassword.value;
	document.ChangeWebsitePassword.oldpassword.value=ksec_gen(document.ChangeWebsitePassword.oldpassword.value);	
	document.ChangeWebsitePassword.newpassword.value=ksec_gen(document.ChangeWebsitePassword.newpassword.value);
	document.ChangeWebsitePassword.confirmpassword.value=ksec_gen(document.ChangeWebsitePassword.confirmpassword.value);
	var str = document.ChangeWebsitePassword.confirmpassword.value;
	var retval=0;
	//alert(document.ChangeWebsitePassword.oldpassword.value);
	//retval = checkvalidpass(str);

	/*if(retval == -1)
	{
		alert("For Security Reasons this password is not accepted. Please Try a Different Password");
		document.ChangeWebsitePassword.newpassword.value="";
		document.ChangeWebsitePassword.confirmpassword.value="";
		document.ChangeWebsitePassword.oldpassword.value="";
		return;
	}
	else*/
	
		
		myBrowser = navigator.appVersion;
		browser = navigator.appName;
		opersys = navigator.platform;
		browserCheck = "bad";
		// if greater than or equal to Netscape 4.02
		if (browser.indexOf("Netscape") != -1) 
		{
			myBrowserNet = navigator.appVersion.substr(0,4);
			document.getElementById("tbdiv").style.visibility="hidden";
			if (myBrowserNet >= "4.02") 
			{
				browserCheck = "bad";
			}
		}
		
		// if greater than or equal to IE 4.0 (other than MAC)  
		else if (browser.indexOf("Microsoft") != -1) 
		{
			myBrowserIe = navigator.appVersion.substr(22,3);
			document.all.tbdiv.style.visibility = "hidden"; 
			if (myBrowserIe >= "4.0") 
			{
				browserCheck = "good";
			}
		}
		
		
		//document.ChangeWebsitePassword.action = '/itrade/user/macct.exe';
		document.ChangeWebsitePassword.submit();
	
	
	/*var str_url="action="+document.ChangeWebsitePassword.action.value;
	str_url+="&url="+document.ChangeWebsitePassword.url.value;
	str_url+="&user_id="+document.ChangeWebsitePassword.user_id.value;
	str_url+="&newpwd="+document.ChangeWebsitePassword.newpwd.value;
	str_url+="&oldpassword="+document.ChangeWebsitePassword.oldpassword.value;
	str_url+="&newpassword="+document.ChangeWebsitePassword.newpassword.value;
	str_url+="&confirmpassword="+document.ChangeWebsitePassword.confirmpassword.value;*/
	//loadCGI("itrade/user/macct.exe?"+str_url);
	//alert("after loadCGI");
	document.getElementById("tbdiv").style.visibility="visible";
	//alert("after display");

	
}
function checkvalidpass(pass)
{
	var valid=0;
	var validpass = pass;
	//alert(validpass);
	for(i=0;i<validpass.length;i++)
	{
		if(validpass.charAt(i) == "0")
		{
			if(i%2 == 0)
			{
				// alert(i);
				if(i<(validpass.length-1))
				if(validpass.charAt(i+1) == "0")
				{
					valid=-1;
					break;
				}
			}
		}
	}
	return valid;
}

function  checkpassword()
{
	if (document.ChangeWebsitePassword.oldpassword.value == "")
	{
		alert("Old Password cannot be blank");
		document.ChangeWebsitePassword.oldpassword.focus();
		return (false);
	}
	if (document.ChangeWebsitePassword.newpassword.value == "")
	{
		alert("New Password cannot be blank");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}

	if (document.ChangeWebsitePassword.newpassword.value.length < 6 || 
		document.ChangeWebsitePassword.newpassword.value.length > 10 )
	{
		alert("Length of password should be between 6 to 10 characters");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}

	if(document.ChangeWebsitePassword.newpassword.value == document.ChangeWebsitePassword.user_id.value )
	{
		alert("Password can not be same as user id");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}

	var checkOK = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz@-_0123456789";
	var checkStr = document.ChangeWebsitePassword.newpassword.value;
	var allValid = true;
	var numcount=0;
	var chcount=0;
	var splchcount=0;
	for (i = 0;  i < checkStr.length;  i++)
	{
		ch = checkStr.charAt(i);
		if (ch>='0' && ch<='9')
			numcount++;
		else if((ch>='A' && ch<='Z')||(ch>='a' && ch<='z'))
			chcount++;
		else if((ch=='@'))
			splchcount++;
		for (j = 0;  j < checkOK.length;  j++)
		if (ch == checkOK.charAt(j))
			break;
		if (j == checkOK.length)
		{
			allValid = false;
			break;
		}
	}

	if (!allValid)
	{
		alert("Invalid password. Enter only alphanumeric characters and @,-,_");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}

	if (numcount==0)
	{
		alert("Password must contain at least one number");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}
	if (chcount==0)
	{
		alert("Password must contain at least one character");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}
	if (chcount==0 && splchcount==0)
	{
		alert("Password should be alphanumeric");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}

	if (document.ChangeWebsitePassword.confirmpassword.value == "")
	{
		alert("Re-enter the password");
		document.ChangeWebsitePassword.confirmpassword.focus();
		return (false);
	}
	if (document.ChangeWebsitePassword.newpassword.value == document.ChangeWebsitePassword.oldpassword.value)
	{
		alert("Old password and new password should not be the same");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}
	var temp_pwd = document.ChangeWebsitePassword.newpassword.value ;
	if(temp_pwd.toUpperCase() == document.ChangeWebsitePassword.user_id.value )
	{
		alert("Password can not be same as user id");
		document.ChangeWebsitePassword.newpassword.focus();
		return (false);
	}
	if (document.ChangeWebsitePassword.newpassword.value != document.ChangeWebsitePassword.confirmpassword.value)
	{ 
		alert("Re-enter password should be the same as the password field");
		document.ChangeWebsitePassword.confirmpassword.focus();
		return (false);
	}
}

function LeftTrim(s) 
{    
	var l=0;
	while(l < s.length && s.charAt(l) == ' ')
	{
		l++;
	}
	return s.substring(l, s.length);
} 
function RightTrim(s)
{  
	var r=s.length-1;
	while(r > 0 && s.charAt(r) == ' ')
	{
		r-=1;
	}
	return s.substring(0, r+1);
} 


	</SCRIPT>
	<SCRIPT LANGUAGE="JAVASCRIPT" SRC="/resources/trading/style/common.js"></SCRIPT>
	<script type="text/javascript" src="/resources/trading/js/ksec.js"></script>

	</HEAD>
	

<BODY LEFTMARGIN=20 >
<!--
	<div id="hdr_section">
	<div class="hdr_top">
	<div class="align_center"><a href="http://www.kotaksecurities.com" target="_blank" "=""><div class="ksec_logo"></div></a>
		<div id ="user_info"></div>
		<div id='lmts_disp'></div>
	</div>
	</div>
--></SCRIPT>
	<SCRIPT LANGUAGE="JAVASCRIPT" SRC="/resources/trading/style/common.js"></SCRIPT>
	<script type="text/javascript" src="/resources/trading/js/ksec.js"></script>

	</HEAD>
	

<BODY LEFTMARGIN=20 >
<!--
	<div id="hdr_section">
	<div class="hdr_top">
	<div class="align_center"><a href="http://www.kotaksecurities.com" target="_blank" "=""><div class="ksec_logo"></div></a>
		<div id ="user_info"></div>
		<div id='lmts_disp'></div>
	</div>
	</div>
-->
<div id="header"  ></div>
		<div id="container">
		<div class="align_center"> <!-- "align_center" class is to align the content centered to page-->

<form name="ChangeWebsitePassword" method="post" action="/itrade/user/macct.exe">
	<h2><span class="page_heading">Change Website Password</h2>
	<p class="tinside">Please enter the following details to change your Website Password.</p>
    <hr class="dotted_line">
    <table>

			<tbody style="font-size:12px;">
				<tr> 
		            <td class="tdwidth25">User ID</td>				    
		            <td  class="tinside tdwidth45">RADHE_1955</td>
	          	</tr>
				<tr> 
		            <td>Old Password &nbsp;<font class="red_text">*</font></td>
		            <td class="tinside"><input class="tbox1" id="pwd1" name="oldpassword" maxlength="32" type="password"></td>

		        </tr>
		        <tr> 
		            <td>New Password&nbsp;<font class="red_text">*</font></td>
		            <td class="tinside"><input class="tbox1" id="pwd2" name="newpassword" maxlength="32" type="password"></td>
				 </tr>
				<tr>
					<td>Confirm Password&nbsp;<font class="red_text">*</font></td>

					<td class="tinside">
						<input class="tbox1" id="pwd3" name="confirmpassword" maxlength="32" type="password">
					</td>
				 </tr>				 
			</tbody>
			</table>
        <hr class="dotted_line"/> 
	<div id="tbdiv" align="left">					
		<a class="btn_blue btn_small" href="http://10.6.202.134/itrade/user/welcome.exe?action=chk_seckey_stat" >SUBMIT</a>
	</div>
				
							
	<input name="action" value="C" type="hidden">

	<input name="url" value="/itrade/user/macct.exe" type="hidden">
	<input name="user_id" value="RADHE_1955" type="hidden">
	<input name="newpwd" value="" type="hidden">
</form>

<div class="notes_area">
<b class="font_12">Important Note</b>
	<div class="box_border font_12" style="margin-top:10px;">
    	Website Password Criteria:
  		<ol style="padding:0 10px 0 30px !important;">
           <li>The password cannot include special characters except @,- and _</li>

            <li>It cannot be the same as your previous website password.</li>            
          </ol>
          <b>Hint:</b>&nbsp;&nbsp; A strong password includes at least one special character, a numeric character and one or more capital letters.
        </div>
</div>
	
	</div>
   </div>
   <br/><br/><br/><br/><br/><br/><br/>
<script type="text/javascript" charset="utf-8" src="/resources/trading/js/profile/default.js"></script>   <!--for main js-->
<div id="disp_footer" ></div>
<script>  display_header(); display_footer(); </script>
