<html>
<body>
<!--StartFragment--><h1 data-start="256" data-end="309">📄 Teste de Envio Manual com Dongle USB via Minicom</h1>
<p data-start="311" data-end="496">Este procedimento demonstra como <strong data-start="344" data-end="373">enviar manualmente um SMS</strong> utilizando um <strong data-start="388" data-end="414">modem GSM USB (dongle)</strong> através de comandos <strong data-start="435" data-end="441">AT</strong> no terminal, usando o utilitário <strong data-start="475" data-end="486">minicom</strong> no Linux.</p>
<hr data-start="498" data-end="501">
<h2 data-start="503" data-end="523">🧰 Pré-requisitos</h2>
<ul data-start="525" data-end="695">
<li data-start="525" data-end="563">
<p data-start="527" data-end="563">Linux (Debian/Ubuntu ou derivados)</p>
</li>
<li data-start="564" data-end="619">
<p data-start="566" data-end="619">Modem GSM USB (ex.: Huawei E220 / E330C / ZTE MFxx)</p>
</li>
<li data-start="620" data-end="665">
<p data-start="622" data-end="665">Chip ativo inserido corretamente no modem</p>
</li>
<li data-start="666" data-end="695">
<p data-start="668" data-end="695">Pacote <code data-start="675" data-end="684">minicom</code> instalado:</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="697" data-end="749"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo apt update
sudo apt install minicom
</span></span></code></div></div></pre>
<hr data-start="751" data-end="754">
<h2 data-start="756" data-end="793">🔌 1. Identificar a Porta do Modem</h2>
<p data-start="795" data-end="853">Após conectar o modem USB, descubra a porta serial criada:</p>
<pre class="overflow-visible!" data-start="855" data-end="883"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>dmesg | grep </span><span><span class="hljs-built_in">tty</span></span><span>
</span></span></code></div></div></pre>
<p data-start="885" data-end="900">A saída típica:</p>
<pre class="overflow-visible!" data-start="902" data-end="1146"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-number">12345.678901</span></span><span>] usb </span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-number">1.4</span></span><span>: GSM </span><span><span class="hljs-title function_">modem</span></span><span> </span><span><span class="hljs-params">(<span class="hljs-number">1</span></span></span><span>-port) converter now attached to ttyUSB0
[</span><span><span class="hljs-number">12345.679123</span></span><span>] usb </span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-number">1.4</span></span><span>: GSM </span><span><span class="hljs-title function_">modem</span></span><span> </span><span><span class="hljs-params">(<span class="hljs-number">1</span></span></span><span>-port) converter now attached to ttyUSB1
[</span><span><span class="hljs-number">12345.679456</span></span><span>] usb </span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-number">1.4</span></span><span>: GSM </span><span><span class="hljs-title function_">modem</span></span><span> </span><span><span class="hljs-params">(<span class="hljs-number">1</span></span></span><span>-port) converter now attached to ttyUSB2
</span></span></code></div></div></pre>
<p data-start="1148" data-end="1206">👉 Normalmente, a porta usada para SMS é <strong data-start="1189" data-end="1205">/dev/ttyUSB2</strong>.</p>
<hr data-start="1208" data-end="1211">
<h2 data-start="1213" data-end="1238">🖥️ 2. Abrir o Minicom</h2>
<pre class="overflow-visible!" data-start="1240" data-end="1290"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo minicom -D /dev/ttyUSB2 -b 115200
</span></span></code></div></div></pre>
<p data-start="1292" data-end="1350">Se for outra porta, substitua <code data-start="1322" data-end="1336">/dev/ttyUSB2</code> pela correta.</p>
<p data-start="1352" data-end="1421">Para sair do minicom a qualquer momento:<br data-start="1392" data-end="1395">
<strong data-start="1395" data-end="1407">Ctrl + A</strong>, depois <strong data-start="1416" data-end="1421">X</strong></p>
<hr data-start="1423" data-end="1426">
<h2 data-start="1428" data-end="1467">🧪 3. Testar Comunicação com o Modem</h2>
<p data-start="1469" data-end="1476">Digite:</p>
<pre class="overflow-visible!" data-start="1478" data-end="1492"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT
</span></span></code></div></div></pre>
<p data-start="1494" data-end="1514">✅ Resposta esperada:</p>
<pre class="overflow-visible!" data-start="1515" data-end="1525"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">OK</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1527" data-end="1584">Se não responder, verifique a porta e o encaixe do modem.</p>
<hr data-start="1586" data-end="1589">
<h2 data-start="1591" data-end="1626">📶 4. Verificar Registro na Rede</h2>
<pre class="overflow-visible!" data-start="1628" data-end="1648"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CREG?
</span></span></code></div></div></pre>
<ul data-start="1650" data-end="1823">
<li data-start="1650" data-end="1699">
<p data-start="1652" data-end="1699"><code data-start="1652" data-end="1664">+CREG: 0,1</code> → ✅ Registrado na rede doméstica</p>
</li>
<li data-start="1700" data-end="1742">
<p data-start="1702" data-end="1742"><code data-start="1702" data-end="1714">+CREG: 0,5</code> → ✅ Registrado em roaming</p>
</li>
<li data-start="1743" data-end="1789">
<p data-start="1745" data-end="1789"><code data-start="1745" data-end="1757">+CREG: 0,2</code> → Procurando rede ⏳ (aguarde)</p>
</li>
<li data-start="1790" data-end="1823">
<p data-start="1792" data-end="1823"><code data-start="1792" data-end="1804">+CREG: 0,0</code> → Não registrado ❌</p>
</li>
</ul>
<p data-start="1825" data-end="1860">Você também pode verificar o sinal:</p>
<pre class="overflow-visible!" data-start="1862" data-end="1880"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CSQ
</span></span></code></div></div></pre>
<p data-start="1882" data-end="1933">Valores acima de <code data-start="1899" data-end="1903">10</code> geralmente indicam bom sinal.</p>
<hr data-start="1935" data-end="1938">
<h2 data-start="1940" data-end="1988">🔐 5. Verificar e Liberar PIN (se necessário)</h2>
<pre class="overflow-visible!" data-start="1990" data-end="2010"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CPIN?
</span></span></code></div></div></pre>
<ul data-start="2012" data-end="2115">
<li data-start="2012" data-end="2048">
<p data-start="2014" data-end="2048"><code data-start="2014" data-end="2028">+CPIN: READY</code> ✅ — Chip liberado</p>
</li>
<li data-start="2049" data-end="2115">
<p data-start="2051" data-end="2082"><code data-start="2051" data-end="2067">+CPIN: SIM PIN</code> → inserir PIN:</p>
<pre class="overflow-visible!" data-start="2085" data-end="2115"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CPIN="1234"
</span></span></code></div></div></pre>
</li>
</ul>
<hr data-start="2117" data-end="2120">
<h2 data-start="2122" data-end="2153">💬 6. Enviar SMS Manualmente</h2>
<ol data-start="2155" data-end="2543">
<li data-start="2155" data-end="2211">
<p data-start="2158" data-end="2180">Ativar <strong data-start="2165" data-end="2179">modo texto</strong>:</p>
<pre class="overflow-visible!" data-start="2184" data-end="2211"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CMGF=1
</span></span></code></div></div></pre>
</li>
<li data-start="2213" data-end="2275">
<p data-start="2216" data-end="2240">Definir codificação GSM:</p>
<pre class="overflow-visible!" data-start="2244" data-end="2275"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CSCS="GSM"
</span></span></code></div></div></pre>
</li>
<li data-start="2277" data-end="2370">
<p data-start="2280" data-end="2327">Iniciar envio (substitua pelo número desejado):</p>
<pre class="overflow-visible!" data-start="2331" data-end="2370"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>AT+CMGS="16997198373"
</span></span></code></div></div></pre>
</li>
<li data-start="2372" data-end="2503">
<p data-start="2375" data-end="2404">Quando aparecer o prompt <code data-start="2400" data-end="2403">&gt;</code>:</p>
<pre class="overflow-visible!" data-start="2408" data-end="2423"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-quote">&gt;
</span></span></span></code></div></div></pre>
<p data-start="2428" data-end="2461">Digite sua mensagem, por exemplo:</p>
<pre class="overflow-visible!" data-start="2465" data-end="2503"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">teste</span></span><span> manual via minicom
</span></span></code></div></div></pre>
</li>
<li data-start="2505" data-end="2543">
<p data-start="2508" data-end="2543">Pressione <strong data-start="2518" data-end="2528">CTRL+Z</strong> para enviar 📤</p>
</li>
</ol>
<p data-start="2545" data-end="2565">✅ Resposta esperada:</p>
<pre class="overflow-visible!" data-start="2566" data-end="2586"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-addition">+CMGS: 45</span></span><span>
OK
</span></span></code></div></div></pre>
<hr data-start="2588" data-end="2591">
<h2 data-start="2593" data-end="2614">📌 7. Erros Comuns</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Erro | Significado | Solução
-- | -- | --
+CME ERROR: 10 | SIM não inserido | Recoloque o chip corretamente no modem
+CMS ERROR: 330 | Falha no SIM | Verificar chip em um celular, limpar contatos
+CREG: 0,2 | Procurando rede | Aguardar registro, checar sinal
+CMS ERROR: 500 | Erro genérico | Repetir, verificar sinal, chip e modem

</div></div>
<hr data-start="3463" data-end="3466">
<h2 data-start="3468" data-end="3492">📝 Observações Finais</h2>
<ul data-start="3494" data-end="3739">
<li data-start="3494" data-end="3556">
<p data-start="3496" data-end="3556">Se o chip tiver PIN, ele deve ser liberado antes do envio.</p>
</li>
<li data-start="3557" data-end="3630">
<p data-start="3559" data-end="3630">A codificação <code data-start="3573" data-end="3580">"GSM"</code> evita erros com acentos e caracteres especiais.</p>
</li>
<li data-start="3631" data-end="3739">
<p data-start="3633" data-end="3739">Para automatizar este processo, scripts Bash ou PHP podem enviar os comandos sem precisar abrir o minicom.</p></li></ul><!--EndFragment-->
</body>
</html>