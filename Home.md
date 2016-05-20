Welcome to the mascara_moedas_completa wiki!

<!DOCTYPE>
<html>
<head>
	<title>MASCARA MOEDA - com auto complite (00,000)</title>
	<script type="text/javascript">

		function pad(n, width, z) {
			z = z || '0';
			n = n + '';
			return n.length >= width ? n : new Array(width - n.length + 1).join(z) + n;
		}

		function maskIt(w,e,m,r,a){
			w.value = pad(w.value, 6);
			// Cancela se o evento for Backspace
			if (!e) var e = window.event
			if (e.keyCode) code = e.keyCode;
			else if (e.which) code = e.which;

			// Variáveis da função
			var txt  = (!r) ? w.value.replace(/[^\d]+/gi,'') : w.value.replace(/[^\d]+/gi,'').reverse();
			var mask = (!r) ? m : m.reverse();
			var pre  = (a ) ? a.pre : "";
			var pos  = (a ) ? a.pos : "";
			var ret  = "";

			// verificação do brackspace
			//if(code == 9 || code == 8 || txt.length == mask.replace(/[^#]+/g,'').length) return false;

			// Loop na máscara para aplicar os caracteres
			for(var x=0,y=0, z=mask.length;x<z && y<txt.length;){
				if(mask.charAt(x)!='#'){
					ret += mask.charAt(x); x++; 
				} 
				else {
					ret += txt.charAt(y); y++; x++; 
				}
			}
			
			// Retorno da função
			ret = (!r) ? ret : ret.reverse()
			w.value = pre+ret+pos
		}

		// Novo método para o objeto 'String'
		String.prototype.reverse = function(){
			return this.split('').reverse().join('');
		};
	</script>
</head>
<body>
	<h1>MASCARA MOEDA - com auto complite (00,000)</h1>
	<br><br>
	<br><br>
	<input type="Text" name="operando1" value="" size="12" onkeyup="maskIt(this,event,'##,###',true)" dir="rtl" > 
	<br/> 
</body>
</html>