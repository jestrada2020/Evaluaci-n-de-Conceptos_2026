---
title: "Evaluación: La Derivada y el Problema de la Recta Tangente"
---





# La Derivada y el Problema de la Recta Tangente - Sección 2.1



### Categoría A: Estimación Geométrica de Pendientes y Desigualdades

En esta primera sección, analizaremos el significado de las pendientes de las rectas secantes y tangentes sobre curvas convexas y cóncavas.


```{=html}
<div class="plotly html-widget html-fill-item" id="htmlwidget-01a3d4094f75bdf33fee" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-01a3d4094f75bdf33fee">{"x":{"visdat":{"34315e670cdb":["function () ","plotlyVisDat"]},"cur_data":"34315e670cdb","attrs":{"34315e670cdb":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#1E3A8A","width":4},"name":"f(x) = 6 - 4/x","showlegend":true,"inherit":true},"34315e670cdb.1":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#10B981","width":3,"dash":"dash"},"name":"Secante (A a B)","showlegend":true,"inherit":true},"34315e670cdb.2":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#EF4444","width":3},"name":"Tangente en A","showlegend":true,"inherit":true},"34315e670cdb.3":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":1,"y":2,"type":"scatter","mode":"markers+text","marker":{"color":"#EF4444","size":10},"text":"A(1, 2)","textposition":"bottom right","name":"Punto A","showlegend":false,"inherit":true},"34315e670cdb.4":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":4,"y":5,"type":"scatter","mode":"markers+text","marker":{"color":"#10B981","size":10},"text":"B(4, 5)","textposition":"top left","name":"Punto B","showlegend":false,"inherit":true}},"layout":{"margin":{"b":40,"l":40,"t":50,"r":40},"title":{"text":"<b>Figura 1. Pendientes Secantes y Tangentes en f(x) = 6 - 4/x<\/b>","font":{"family":"Outfit, sans-serif","size":15,"color":"#1E293B"}},"xaxis":{"domain":[0,1],"automargin":true,"title":"x","range":[0.5,5.2000000000000002],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"yaxis":{"domain":[0,1],"automargin":true,"title":"y","range":[0,7],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"plot_bgcolor":"#F8FAFC","paper_bgcolor":"#F8FAFC","hovermode":"closest","showlegend":true},"source":"A","config":{"modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"data":[{"x":[0.69999999999999996,0.721608040201005,0.74321608040201004,0.76482412060301508,0.78643216080402001,0.80804020100502505,0.82964824120603009,0.85125628140703513,0.87286432160804017,0.8944723618090451,0.91608040201005014,0.93768844221105518,0.95929648241206023,0.98090452261306527,1.0025125628140703,1.0241206030150753,1.0457286432160804,1.0673366834170854,1.0889447236180905,1.1105527638190953,1.1321608040201006,1.1537688442211054,1.1753768844221104,1.1969849246231155,1.2185929648241205,1.2402010050251255,1.2618090452261306,1.2834170854271356,1.3050251256281407,1.3266331658291457,1.3482412060301505,1.3698492462311558,1.3914572864321606,1.4130653266331659,1.4346733668341707,1.4562814070351759,1.4778894472361808,1.4994974874371858,1.5211055276381908,1.5427135678391959,1.5643216080402009,1.585929648241206,1.607537688442211,1.6291457286432158,1.6507537688442211,1.6723618090452259,1.6939698492462312,1.715577889447236,1.737185929648241,1.7587939698492461,1.7804020100502511,1.8020100502512562,1.8236180904522612,1.8452261306532662,1.8668341708542713,1.8884422110552763,1.9100502512562814,1.9316582914572864,1.9532663316582912,1.9748743718592963,1.9964824120603013,2.0180904522613066,2.0396984924623114,2.0613065326633162,2.0829145728643215,2.1045226130653267,2.1261306532663315,2.1477386934673364,2.1693467336683416,2.1909547738693469,2.2125628140703517,2.2341708542713565,2.2557788944723614,2.2773869346733666,2.2989949748743719,2.3206030150753767,2.3422110552763815,2.3638190954773868,2.385427135678392,2.4070351758793969,2.4286432160804017,2.4502512562814069,2.4718592964824122,2.493467336683417,2.5150753768844218,2.5366834170854267,2.5582914572864319,2.5798994974874372,2.601507537688442,2.6231155778894468,2.6447236180904521,2.6663316582914574,2.6879396984924622,2.709547738693467,2.7311557788944718,2.7527638190954775,2.7743718592964823,2.7959798994974872,2.817587939698492,2.8391959798994977,2.8608040201005025,2.8824120603015073,2.9040201005025121,2.925628140703517,2.9472361809045227,2.9688442211055275,2.9904522613065323,3.0120603015075371,3.0336683417085428,3.0552763819095476,3.0768844221105525,3.0984924623115573,3.120100502512563,3.1417085427135678,3.1633165829145726,3.1849246231155774,3.2065326633165823,3.228140703517588,3.2497487437185928,3.2713567839195976,3.2929648241206024,3.3145728643216081,3.336180904522613,3.3577889447236178,3.3793969849246226,3.4010050251256283,3.4226130653266331,3.4442211055276379,3.4658291457286428,3.4874371859296476,3.5090452261306533,3.5306532663316581,3.5522613065326629,3.5738693467336677,3.5954773869346734,3.6170854271356783,3.6386934673366831,3.6603015075376879,3.6819095477386936,3.7035175879396984,3.7251256281407032,3.7467336683417081,3.7683417085427129,3.7899497487437186,3.8115577889447234,3.8331658291457282,3.8547738693467331,3.8763819095477388,3.8979899497487436,3.9195979899497484,3.9412060301507532,3.9628140703517589,3.9844221105527637,4.0060301507537686,4.0276381909547734,4.0492462311557782,4.0708542713567839,4.0924623115577887,4.1140703517587935,4.1356783919597984,4.1572864321608041,4.1788944723618089,4.2005025125628137,4.2221105527638185,4.2437185929648242,4.2653266331658291,4.2869346733668339,4.3085427135678387,4.3301507537688435,4.3517587939698492,4.373366834170854,4.3949748743718589,4.4165829145728637,4.4381909547738694,4.4597989949748742,4.481407035175879,4.5030150753768838,4.5246231155778895,4.5462311557788944,4.5678391959798992,4.589447236180904,4.6110552763819088,4.6326633165829145,4.6542713567839193,4.6758793969849242,4.697487437185929,4.7190954773869347,4.7407035175879395,4.7623115577889443,4.78391959798995,4.8055276381909549,4.8271356783919597,4.8487437185929645,4.8703517587939693,4.891959798994975,4.9135678391959798,4.9351758793969847,4.9567839195979895,4.9783919597989952,5],"y":[0.28571428571428559,0.45682451253481915,0.61798512508451608,0.77003942181340346,0.91373801916932873,1.0497512437810936,1.1786795881284071,1.3010625737898467,1.4173862982153134,1.5280898876404487,1.6335710367526053,1.7341907824222931,1.8302776322682028,1.9221311475409832,2.0100250626566414,2.0942100098135428,2.1749159058145122,2.2523540489642184,2.3267189663128751,2.3981900452488683,2.4669329782512208,2.5331010452961666,2.5968362548097472,2.6582703610411413,2.717525773195876,2.7747163695299837,2.82994822779769,2.883320281910728,2.9349249133615709,2.9848484848484849,3.0331718225866564,3.0799706529713866,3.1253159985554348,3.1692745376955904,3.2119089316987739,3.2532781228433403,3.2934376062563753,3.3324396782841821,3.3703336636934256,3.4071661237785014,3.4429810472213296,3.4778200253485423,3.5117224132541418,3.544725478099938,3.5768645357686455,3.6081730769230766,3.6386828834173834,3.6684241359109548,3.6974255134509688,3.7257142857142855,3.7533163985323172,3.7802565532626882,3.8065582805180491,3.8322440087145968,3.857335127860027,3.8818520489622137,3.9058142594054197,3.9292403746097815,3.9521481862618986,3.9745547073791347,3.9964762144475205,4.0179282868525892,4.0389258438038924,4.0594831789371035,4.079613992762364,4.0993314231136582,4.1186480737414319,4.1375760411792228,4.1561269400046328,4.1743119266055047,4.1921417215534866,4.2096266306792618,4.226776564936511,4.2436010591350399,4.2601092896174864,4.2763100909484626,4.2922119716798965,4.3078231292517009,4.3231514640825788,4.3382045929018789,4.3529898613697497,4.3675143560295329,4.3817849156332587,4.3958081418782751,4.4095904095904093,4.4231378763866873,4.43645649184836,4.449552006232957,4.4624299787521728,4.4750957854406126,4.4875546266387989,4.4998115341123253,4.5118713778276316,4.5237388724035608,4.5354185832566696,4.546914932457101,4.558232204310813,4.5693745506829622,4.5803459960763329,4.5911504424778764,4.6017916739855966,4.6122733612273361,4.6225990655822802,4.6327722432153893,4.6427962489343564,4.6526743398781312,4.6624096790455383,4.6720053386720046,4.6814643034619845,4.6907894736842106,4.6999836681365341,4.709049626986701,4.7179900144950881,4.7268074216250797,4.7355043685464651,4.7440833070369202,4.7525466227863973,4.7608966376089663,4.7691356115664139,4.7772657450076803,4.785289180528002,4.793208004851425,4.8010242506401566,4.8087398982340614,4.81635687732342,4.8238770685579198,4.8313023050946997,4.8386343740881239,4.8458750181238219,4.8530259365994235,4.8600887870542744,4.8670651864503274,4.8739567124062813,4.8807649043869512,4.8874912648497553,4.8941372603500977,4.9007043226073748,4.9071938495332237,4.9136072062235563,4.9199457259158752,4.92621071091326,4.9324034334763951,4.9385251366848912,4.9445770352691589,4.9505603164139753,4.9564761405348712,4.9623256420284187,4.9681099299974072,4.9738300889519138,4.9794871794871796,4.9850822389391816,4.9906162820187676,4.9960903014251485,5.001505268439538,5.0068621334996877,5.0121618267560191,5.0174052586100482,5.0225933202357567,5.0277268840845242,5.0328068043742409,5.037833917563157,5.0428090428090426,5.0477329824141641,5.052606522256605,5.0574304322084078,5.0622054665409992,5.0669323643183679,5.0716118497783995,5.0762446327027968,5.0808314087759818,5.0853728599333561,5.0898696546992905,5.0943224485151894,5.0987318840579707,5.1030985915492959,5.1074231890558419,5.1117062827809399,5.1159484673478453,5.1201503260749419,5.1243124312431245,5.1284353443556334,5.1325196163905842,5.1365657880464255,5.140574389980566,5.1445459430413756,5.1484809584937956,5.152379938238739,5.1562433750264995,5.1600717526643454,5.1638655462184877,5.1676252222106029,5.1713512388090779,5.175044046015131,5.1787040858439948,5.1823317925012837,5.185927592554715,5.1894919051013133,5.1930251419302511,5.1965277076814376,5.2000000000000002],"type":"scatter","mode":"lines","line":{"color":"#1E3A8A","width":4},"name":"f(x) = 6 - 4/x","showlegend":true,"marker":{"color":"rgba(31,119,180,1)","line":{"color":"rgba(31,119,180,1)"}},"error_y":{"color":"rgba(31,119,180,1)"},"error_x":{"color":"rgba(31,119,180,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[0.80000000000000004,0.83737373737373744,0.87474747474747483,0.91212121212121222,0.94949494949494961,0.9868686868686869,1.0242424242424244,1.0616161616161617,1.098989898989899,1.1363636363636365,1.173737373737374,1.2111111111111112,1.2484848484848485,1.285858585858586,1.3232323232323233,1.3606060606060608,1.3979797979797981,1.4353535353535354,1.4727272727272729,1.5101010101010104,1.5474747474747477,1.584848484848485,1.6222222222222222,1.6595959595959597,1.6969696969696972,1.7343434343434345,1.7717171717171718,1.8090909090909093,1.8464646464646466,1.8838383838383841,1.9212121212121214,1.9585858585858589,1.9959595959595962,2.0333333333333332,2.0707070707070709,2.1080808080808082,2.1454545454545455,2.1828282828282832,2.2202020202020205,2.2575757575757578,2.2949494949494955,2.3323232323232324,2.3696969696969701,2.4070707070707074,2.4444444444444446,2.4818181818181824,2.5191919191919192,2.5565656565656569,2.5939393939393942,2.6313131313131315,2.6686868686868692,2.7060606060606061,2.7434343434343438,2.7808080808080811,2.8181818181818183,2.8555555555555561,2.8929292929292929,2.9303030303030306,2.9676767676767684,3.0050505050505052,3.0424242424242429,3.0797979797979798,3.1171717171717175,3.1545454545454552,3.191919191919192,3.2292929292929298,3.2666666666666666,3.3040404040404043,3.3414141414141421,3.3787878787878789,3.4161616161616166,3.4535353535353543,3.4909090909090912,3.5282828282828289,3.5656565656565657,3.6030303030303035,3.6404040404040412,3.677777777777778,3.7151515151515158,3.7525252525252526,3.7898989898989903,3.827272727272728,3.8646464646464649,3.9020202020202026,3.9393939393939394,3.9767676767676772,4.0141414141414149,4.0515151515151517,4.0888888888888895,4.1262626262626263,4.163636363636364,4.2010101010101017,4.2383838383838386,4.2757575757575763,4.313131313131314,4.3505050505050509,4.3878787878787886,4.4252525252525254,4.4626262626262632,4.5],"y":[1.8,1.8373737373737375,1.8747474747474748,1.9121212121212121,1.9494949494949496,1.9868686868686869,2.0242424242424244,2.0616161616161617,2.098989898989899,2.1363636363636367,2.173737373737374,2.2111111111111112,2.2484848484848485,2.2858585858585858,2.3232323232323235,2.3606060606060608,2.3979797979797981,2.4353535353535354,2.4727272727272727,2.5101010101010104,2.5474747474747477,2.584848484848485,2.6222222222222222,2.6595959595959595,2.6969696969696972,2.7343434343434345,2.7717171717171718,2.8090909090909095,2.8464646464646464,2.8838383838383841,2.9212121212121214,2.9585858585858587,2.9959595959595964,3.0333333333333332,3.0707070707070709,3.1080808080808082,3.1454545454545455,3.1828282828282832,3.2202020202020205,3.2575757575757578,3.2949494949494955,3.3323232323232324,3.3696969696969701,3.4070707070707074,3.4444444444444446,3.4818181818181824,3.5191919191919192,3.5565656565656569,3.5939393939393942,3.6313131313131315,3.6686868686868692,3.7060606060606061,3.7434343434343438,3.7808080808080811,3.8181818181818183,3.8555555555555561,3.8929292929292929,3.9303030303030306,3.9676767676767684,4.0050505050505052,4.0424242424242429,4.0797979797979798,4.1171717171717175,4.1545454545454552,4.191919191919192,4.2292929292929298,4.2666666666666666,4.3040404040404043,4.3414141414141421,4.3787878787878789,4.4161616161616166,4.4535353535353543,4.4909090909090912,4.5282828282828289,4.5656565656565657,4.6030303030303035,4.6404040404040412,4.677777777777778,4.7151515151515158,4.7525252525252526,4.7898989898989903,4.827272727272728,4.8646464646464649,4.9020202020202026,4.9393939393939394,4.9767676767676772,5.0141414141414149,5.0515151515151517,5.0888888888888895,5.1262626262626263,5.163636363636364,5.2010101010101017,5.2383838383838386,5.2757575757575763,5.313131313131314,5.3505050505050509,5.3878787878787886,5.4252525252525254,5.4626262626262632,5.5],"type":"scatter","mode":"lines","line":{"color":"#10B981","width":3,"dash":"dash"},"name":"Secante (A a B)","showlegend":true,"marker":{"color":"rgba(255,127,14,1)","line":{"color":"rgba(255,127,14,1)"}},"error_y":{"color":"rgba(255,127,14,1)"},"error_x":{"color":"rgba(255,127,14,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[0.80000000000000004,0.81212121212121213,0.82424242424242433,0.83636363636363642,0.84848484848484851,0.8606060606060606,0.8727272727272728,0.88484848484848488,0.89696969696969697,0.90909090909090917,0.92121212121212126,0.93333333333333335,0.94545454545454555,0.95757575757575764,0.96969696969696972,0.98181818181818192,0.99393939393939401,1.0060606060606061,1.0181818181818183,1.0303030303030303,1.0424242424242425,1.0545454545454547,1.0666666666666667,1.0787878787878789,1.0909090909090908,1.103030303030303,1.1151515151515152,1.1272727272727274,1.1393939393939394,1.1515151515151516,1.1636363636363636,1.1757575757575758,1.187878787878788,1.2000000000000002,1.2121212121212122,1.2242424242424244,1.2363636363636363,1.2484848484848485,1.2606060606060607,1.2727272727272727,1.2848484848484849,1.2969696969696969,1.3090909090909091,1.3212121212121213,1.3333333333333335,1.3454545454545455,1.3575757575757577,1.3696969696969696,1.3818181818181818,1.393939393939394,1.4060606060606062,1.4181818181818182,1.4303030303030302,1.4424242424242424,1.4545454545454546,1.4666666666666668,1.478787878787879,1.490909090909091,1.5030303030303029,1.5151515151515151,1.5272727272727273,1.5393939393939395,1.5515151515151515,1.5636363636363637,1.5757575757575757,1.5878787878787879,1.6000000000000001,1.6121212121212123,1.6242424242424243,1.6363636363636362,1.6484848484848484,1.6606060606060606,1.6727272727272728,1.684848484848485,1.696969696969697,1.709090909090909,1.7212121212121212,1.7333333333333334,1.7454545454545456,1.7575757575757576,1.7696969696969698,1.7818181818181817,1.7939393939393939,1.8060606060606061,1.8181818181818181,1.8303030303030303,1.8424242424242425,1.8545454545454545,1.8666666666666667,1.8787878787878789,1.8909090909090909,1.9030303030303031,1.9151515151515153,1.9272727272727272,1.9393939393939394,1.9515151515151516,1.9636363636363636,1.9757575757575758,1.987878787878788,2],"y":[1.2000000000000002,1.2484848484848485,1.2969696969696973,1.3454545454545457,1.393939393939394,1.4424242424242424,1.4909090909090912,1.5393939393939395,1.5878787878787879,1.6363636363636367,1.684848484848485,1.7333333333333334,1.7818181818181822,1.8303030303030305,1.8787878787878789,1.9272727272727277,1.975757575757576,2.0242424242424244,2.0727272727272732,2.1212121212121211,2.1696969696969699,2.2181818181818187,2.2666666666666666,2.3151515151515154,2.3636363636363633,2.4121212121212121,2.4606060606060609,2.5090909090909097,2.5575757575757576,2.6060606060606064,2.6545454545454543,2.7030303030303031,2.7515151515151519,2.8000000000000007,2.8484848484848486,2.8969696969696974,2.9454545454545453,2.9939393939393941,3.0424242424242429,3.0909090909090908,3.1393939393939396,3.1878787878787875,3.2363636363636363,3.2848484848484851,3.3333333333333339,3.3818181818181818,3.4303030303030306,3.4787878787878785,3.5272727272727273,3.5757575757575761,3.6242424242424249,3.6727272727272728,3.7212121212121207,3.7696969696969695,3.8181818181818183,3.8666666666666671,3.9151515151515159,3.9636363636363638,4.0121212121212118,4.0606060606060606,4.1090909090909093,4.1575757575757581,4.2060606060606061,4.2545454545454549,4.3030303030303028,4.3515151515151516,4.4000000000000004,4.4484848484848492,4.4969696969696971,4.545454545454545,4.5939393939393938,4.6424242424242426,4.6909090909090914,4.7393939393939402,4.7878787878787881,4.836363636363636,4.8848484848484848,4.9333333333333336,4.9818181818181824,5.0303030303030303,5.0787878787878791,5.127272727272727,5.1757575757575758,5.2242424242424246,5.2727272727272725,5.3212121212121213,5.3696969696969701,5.418181818181818,5.4666666666666668,5.5151515151515156,5.5636363636363635,5.6121212121212123,5.6606060606060611,5.709090909090909,5.7575757575757578,5.8060606060606066,5.8545454545454545,5.9030303030303033,5.9515151515151521,6],"type":"scatter","mode":"lines","line":{"color":"#EF4444","width":3},"name":"Tangente en A","showlegend":true,"marker":{"color":"rgba(44,160,44,1)","line":{"color":"rgba(44,160,44,1)"}},"error_y":{"color":"rgba(44,160,44,1)"},"error_x":{"color":"rgba(44,160,44,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[1],"y":[2],"type":"scatter","mode":"markers+text","marker":{"color":"#EF4444","size":10,"line":{"color":"rgba(214,39,40,1)"}},"text":"A(1, 2)","textposition":"bottom right","name":"Punto A","showlegend":false,"error_y":{"color":"rgba(214,39,40,1)"},"error_x":{"color":"rgba(214,39,40,1)"},"line":{"color":"rgba(214,39,40,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[4],"y":[5],"type":"scatter","mode":"markers+text","marker":{"color":"#10B981","size":10,"line":{"color":"rgba(148,103,189,1)"}},"text":"B(4, 5)","textposition":"top left","name":"Punto B","showlegend":false,"error_y":{"color":"rgba(148,103,189,1)"},"error_x":{"color":"rgba(148,103,189,1)"},"line":{"color":"rgba(148,103,189,1)"},"xaxis":"x","yaxis":"y","frame":null}],"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ1_1"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ1_1",
  text: "<strong>Pregunta 1.</strong> Considere la gráfica del ejercicio 1a en la página 103, donde se muestra una curva de tipo polinomial de tercer grado que pasa por los puntos <span class=\"math inline\">\\((x_1, y_1)\\)</span> y <span class=\"math inline\">\\((x_2, y_2)\\)</span>. Si observamos las pendientes de las rectas tangentes en ambos puntos, ¿cuál de las siguientes afirmaciones describe de manera correcta la relación entre dichas pendientes?",
  answers: [{"text":"La pendiente en <span class=\"math inline\">\\((x_1, y_1)\\)</span> es cero por ser un máximo local (recta tangente horizontal), mientras que en <span class=\"math inline\">\\((x_2, y_2)\\)</span> la pendiente es positiva porque la función es estrictamente creciente en ese tramo del intervalo.","correct":true,"originalIndex":0},{"text":"Ambas pendientes son negativas ya que la función es estrictamente decreciente en todo su dominio.","correct":false,"originalIndex":1},{"text":"La pendiente en <span class=\"math inline\">\\((x_1, y_1)\\)</span> es positiva y en <span class=\"math inline\">\\((x_2, y_2)\\)</span> es negativa.","correct":false,"originalIndex":2},{"text":"Las pendientes son iguales por tratarse de puntos simétricos del polinomio cúbico.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha identificado correctamente el comportamiento de las pendientes a partir de la geometría visual.",
  incorrectMsg: "Incorrecto. Observe que el punto (x1, y1) está en la cima (cresta) de la curva, donde la tangente es perfectamente horizontal (pendiente nula), mientras que en (x2, y2) la curva sube de izquierda a derecha (pendiente positiva).",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ2_2"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ2_2",
  text: "<strong>Pregunta 2.</strong> Observe la curva parabólica del ejercicio 1b. Si se trazan las tangentes en los puntos <span class=\"math inline\">\\((x_1, y_1)\\)</span> en la rama descendente y <span class=\"math inline\">\\((x_2, y_2)\\)</span> en la rama ascendente, determine los signos de las pendientes correspondientes:",
  answers: [{"text":"La pendiente en <span class=\"math inline\">\\((x_2, y_2)\\)</span> es positiva (función creciente en la rama izquierda) y en <span class=\"math inline\">\\((x_1, y_1)\\)</span> es negativa (función decreciente en la rama derecha).","correct":true,"originalIndex":0},{"text":"Ambas pendientes son positivas debido a la concavidad superior.","correct":false,"originalIndex":1},{"text":"La pendiente en <span class=\"math inline\">\\((x_2, y_2)\\)</span> es negativa y en <span class=\"math inline\">\\((x_1, y_1)\\)</span> es positiva.","correct":false,"originalIndex":2},{"text":"Ambas pendientes son nulas por tratarse de puntos extremos de la parábola.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha relacionado de manera exacta el signo de la pendiente con el carácter creciente o decreciente de la función.",
  incorrectMsg: "Incorrecto. En (x2, y2) la función está subiendo (pendiente positiva), mientras que en (x1, y1) la función está bajando hacia la derecha (pendiente negativa).",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ3_3"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ3_3",
  text: "<strong>Pregunta 3.</strong> A partir de la gráfica interactiva superior (Figura 1), asocie las expresiones algebraicas con sus interpretaciones geométricas correspondientes respecto a la curva cóncava <span class=\"math inline\">\\(f(x) = 6 - \\dfrac{4}{x}\\)</span> y los puntos <span class=\"math inline\">\\(A(1, 2)\\)</span> y <span class=\"math inline\">\\(B(4, 5)\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(f(4) - f(1) = 3\\)</span> representa el cambio neto vertical; la pendiente de la recta secante que une <span class=\"math inline\">\\(A\\)</span> y <span class=\"math inline\">\\(B\\)</span> es <span class=\"math inline\">\\(m_{\\text{sec}} = 1\\)</span>; y la recta secante tiene ecuación <span class=\"math inline\">\\(y = x + 1\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f(4) - f(1)\\)</span> representa la pendiente instantánea de la tangente en el punto medio de la curva.","correct":false,"originalIndex":1},{"text":"La recta secante tiene la ecuación <span class=\"math inline\">\\(y = 4x - 2\\)</span>, la cual es la aproximación lineal en <span class=\"math inline\">\\(x=1\\)</span>.","correct":false,"originalIndex":2},{"text":"La pendiente de la recta secante es <span class=\"math inline\">\\(m_{\\text{sec}} = 4\\)</span> y su ecuación es <span class=\"math inline\">\\(y = 4x + 1\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado que la secante tiene pendiente 1 y ecuación y = x + 1, representando el cambio vertical neto.",
  incorrectMsg: "Incorrecto. La pendiente de la secante es (5-2)/(4-1) = 3/3 = 1. Con el punto (1,2), la ecuación es y - 2 = 1(x - 1), que se simplifica a y = x + 1. El cambio vertical es 5 - 2 = 3.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ4_4"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ4_4",
  text: "<strong>Pregunta 4.</strong> Analizando la concavidad de la curva cóncava hacia abajo <span class=\"math inline\">\\(f(x) = 6 - \\dfrac{4}{x}\\)</span> en la Figura 1, seleccione la opción que contiene las desigualdades correctas al comparar las pendientes de las rectas secantes y la tangente instantánea:",
  answers: [{"text":"<span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} > \\dfrac{f(4) - f(3)}{4 - 3}\\)</span> \\quad y \\quad <span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} < f'(1)\\)</span>","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} < \\dfrac{f(4) - f(3)}{4 - 3}\\)</span> \\quad y \\quad <span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} > f'(1)\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} = \\dfrac{f(4) - f(3)}{4 - 3}\\)</span> \\quad y \\quad <span class=\"math inline\">\\(\\dfrac{f(4) - f(1)}{4 - 1} = f'(1)\\)</span>","correct":false,"originalIndex":2},{"text":"Ambas expresiones del cociente de diferencias son mayores que <span class=\"math inline\">\\(f'(1)\\)</span> debido a la aproximación parabólica local.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha demostrado cómo la concavidad hacia abajo condiciona la ordenación de las pendientes secantes y tangentes.",
  incorrectMsg: "Incorrecto. Debido a que f''(x) < 0 (la función es cóncava hacia abajo), la pendiente de la secante disminuye a medida que nos movemos a la derecha (1 > 0.33) y la pendiente de la secante completa (1) es menor que la pendiente instantánea inicial en el extremo izquierdo f'(1) = 4.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría B: Pendiente de la Recta Tangente en un Punto mediante Límite

En esta sección, calcularemos la pendiente instantánea en un punto $c$ aplicando el límite del cociente de diferencias: $m = \lim_{\Delta x \to 0} \dfrac{f(c+\Delta x) - f(c)}{\Delta x}$.


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ5_5"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ5_5",
  text: "<strong>Pregunta 5.</strong> Calcule el límite del cociente de diferencias para encontrar la pendiente de la recta tangente a la función lineal <span class=\"math inline\">\\(f(x) = 3 - 5x\\)</span> en el punto <span class=\"math inline\">\\((-1, 8)\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(m = \\lim_{\\Delta x \\to 0} \\dfrac{f(-1+\\Delta x) - f(-1)}{\\Delta x} = -5\\)</span>, lo cual es lógico ya que la derivada de cualquier función lineal es constante e igual a su pendiente.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(m = 8\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(m = 3\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(m = -1\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La pendiente es -5, idéntica al coeficiente director de la recta.",
  incorrectMsg: "Incorrecto. Evaluando: f(-1+dx) = 3 - 5(-1+dx) = 8 - 5<em>dx. Entonces [f(-1+dx) - f(-1)]/dx = [8 - 5</em>dx - 8]/dx = -5*dx/dx = -5. El límite es -5.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ6_6"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ6_6",
  text: "<strong>Pregunta 6.</strong> Calcule mediante el proceso de límite la pendiente de la recta tangente a la curva cuadrática <span class=\"math inline\">\\(g(x) = x^2 - 9\\)</span> en el punto <span class=\"math inline\">\\((2, -5)\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(m = \\lim_{\\Delta x \\to 0} \\dfrac{[(2+\\Delta x)^2 - 9] - (-5)}{\\Delta x} = 4\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(m = -5\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(m = -9\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(m = 2\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado que la pendiente de la tangente en (2, -5) es exactamente 4.",
  incorrectMsg: "Incorrecto. Expanda el numerador: (2+dx)^2 - 9 + 5 = 4 + 4<em>dx + (dx)^2 - 4 = 4</em>dx + (dx)^2. Al dividir entre dx queda 4 + dx. Tomando el límite cuando dx tiende a 0, resulta 4.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ7_7"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ7_7",
  text: "<strong>Pregunta 7.</strong> Evalúe la pendiente de la recta tangente a la parábola <span class=\"math inline\">\\(g(x) = 6 - x^2\\)</span> en el punto <span class=\"math inline\">\\((1, 5)\\)</span> mediante la definición de límite del cociente de diferencias:",
  answers: [{"text":"<span class=\"math inline\">\\(m = \\lim_{\\Delta x \\to 0} \\dfrac{[6 - (1+\\Delta x)^2] - 5}{\\Delta x} = -2\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(m = 6\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(m = 1\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(m = 2\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La pendiente instantánea de la parábola invertida en x = 1 es -2.",
  incorrectMsg: "Incorrecto. Expanda el numerador: 6 - (1 + 2<em>dx + (dx)^2) - 5 = 6 - 1 - 2</em>dx - (dx)^2 - 5 = -2*dx - (dx)^2. Al dividir entre dx queda -2 - dx. Su límite es -2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ8_8"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ8_8",
  text: "<strong>Pregunta 8.</strong> Si la altura de un objeto en movimiento sobre el eje vertical está modelada por la función cuadrática <span class=\"math inline\">\\(f(t) = 3t - t^2\\)</span>, determine la velocidad instantánea (pendiente de la recta tangente) en el instante inicial <span class=\"math inline\">\\(t = 0\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(v(0) = \\lim_{\\Delta t \\to 0} \\dfrac{[3(\\Delta t) - (\\Delta t)^2] - 0}{\\Delta t} = 3\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(v(0) = 0\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(v(0) = -1\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(v(0) = 1.5\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La velocidad instantánea inicial en t = 0 es exactamente 3.",
  incorrectMsg: "Incorrecto. Evaluando: f(0+dt) = 3<em>dt - (dt)^2 y f(0) = 0. El cociente es [3</em>dt - (dt)^2]/dt = 3 - dt. Al tomar el límite para dt tendiendo a cero, se obtiene 3.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría C: Cálculo Analítico de Derivadas por la Definición de Límite

A continuación, obtendremos de forma general las funciones derivadas utilizando la definición formal de límite: $f'(x) = \lim_{\Delta x \to 0} \dfrac{f(x+\Delta x) - f(x)}{\Delta x}$.


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ9_9"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ9_9",
  text: "<strong>Pregunta 9.</strong> Utilizando la definición de límite, obtenga la función derivada de la función constante <span class=\"math inline\">\\(f(x) = 7\\)</span> para cualquier número real <span class=\"math inline\">\\(x\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\lim_{\\Delta x \\to 0} \\dfrac{7 - 7}{\\Delta x} = 0\\)</span>, demostrando que una magnitud constante no experimenta variación instantánea en ningún punto.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = 7\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x) = 1\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = x\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La derivada de cualquier constante es siempre igual a cero.",
  incorrectMsg: "Incorrecto. Puesto que f(x+dx) = 7 y f(x) = 7, el numerador es 7 - 7 = 0. El cociente 0/dx es exactamente 0 para cualquier dx diferente de cero, por lo que su límite es 0.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ10_10"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ10_10",
  text: "<strong>Pregunta 10.</strong> Obtenga mediante el proceso de límite la función derivada de la función de primer grado <span class=\"math inline\">\\(h(s) = 3 + \\dfrac{2}{3}s\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(h'(s) = \\lim_{\\Delta s \\to 0} \\dfrac{[3 + \\dfrac{2}{3}(s+\\Delta s)] - (3 + \\dfrac{2}{3}s)}{\\Delta s} = \\dfrac{2}{3}\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(h'(s) = 3\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(h'(s) = \\dfrac{2}{3}s\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(h'(s) = 0\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La derivada de una función lineal f(x) = ax + b es siempre su coeficiente angular 'a'.",
  incorrectMsg: "Incorrecto. Al restar h(s+ds) - h(s), los términos constantes y el término en s se cancelan: 3 + 2/3<em>s + 2/3</em>ds - 3 - 2/3<em>s = 2/3</em>ds. Al dividir entre ds y tomar el límite, queda 2/3.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ11_11"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ11_11",
  text: "<strong>Pregunta 11.</strong> Encuentre la derivada de la función polinomial cuadrática <span class=\"math inline\">\\(f(x) = x^2 + x - 3\\)</span> por medio del límite del cociente de diferencias:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\lim_{\\Delta x \\to 0} \\dfrac{[(x+\\Delta x)^2 + (x+\\Delta x) - 3] - (x^2 + x - 3)}{\\Delta x} = 2x + 1\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = 2x\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x) = x + 1\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = 2x - 3\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado que la derivada de x^2 + x - 3 es 2x + 1.",
  incorrectMsg: "Incorrecto. Desarrollando: [(x^2 + 2x<em>dx + (dx)^2) + x + dx - 3] - (x^2 + x - 3) = 2x</em>dx + (dx)^2 + dx. Al dividir entre dx queda 2x + dx + 1. El límite cuando dx tiende a 0 es 2x + 1.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ12_12"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ12_12",
  text: "<strong>Pregunta 12.</strong> Calcule por definición de límite la función derivada de la función racional <span class=\"math inline\">\\(f(x) = \\dfrac{1}{x-1}\\)</span> en su dominio (<span class=\"math inline\">\\(x \\neq 1\\)</span>):",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\lim_{\\Delta x \\to 0} \\dfrac{\\dfrac{1}{x+\\Delta x-1} - \\dfrac{1}{x-1}}{\\Delta x} = -\\dfrac{1}{(x-1)^2}\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{1}{(x-1)^2}\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x) = -\\dfrac{1}{x-1}\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{1}{x^2}\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado la derivada racional exacta usando la definición de límites.",
  incorrectMsg: "Incorrecto. Al combinar las fracciones del numerador: [(x-1) - (x+dx-1)] / [(x+dx-1)(x-1)] = -dx / [(x+dx-1)(x-1)]. Al dividir por dx y hacer dx -> 0, queda -1 / (x-1)^2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ13_13"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ13_13",
  text: "<strong>Pregunta 13.</strong> Desarrolle el límite del cociente de diferencias aplicando racionalización en el numerador para encontrar la derivada de la función irracional <span class=\"math inline\">\\(f(x) = \\sqrt{x+4}\\)</span>:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\lim_{\\Delta x \\to 0} \\dfrac{\\sqrt{x+\\Delta x+4} - \\sqrt{x+4}}{\\Delta x} = \\dfrac{1}{2\\sqrt{x+4}}\\)</span> para todo <span class=\"math inline\">\\(x > -4\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{1}{\\sqrt{x+4}}\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x) = 2\\sqrt{x+4}\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{1}{2\\sqrt{x}}\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Mediante racionalización ha eliminado la indeterminación de la raíz.",
  incorrectMsg: "Incorrecto. Al multiplicar por el conjugado, el numerador queda (x+dx+4) - (x+4) = dx. Al simplificar dx con el denominador y evaluar en dx = 0, se obtiene 1 / [2*sqrt(x+4)].",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ14_14"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ14_14",
  text: "<strong>Pregunta 14.</strong> Encuentre la función derivada de <span class=\"math inline\">\\(f(x) = \\dfrac{4}{\\sqrt{x}}\\)</span> utilizando el método analítico de límites y racionalización de radicales:",
  answers: [{"text":"<span class=\"math inline\">\\(f'(x) = \\lim_{\\Delta x \\to 0} \\dfrac{\\dfrac{4}{\\sqrt{x+\\Delta x}} - \\dfrac{4}{\\sqrt{x}}}{\\Delta x} = -\\dfrac{2}{x\\sqrt{x}} = -\\dfrac{2}{x^{3/2}}\\)</span>.","correct":true,"originalIndex":0},{"text":"<span class=\"math inline\">\\(f'(x) = -\\dfrac{4}{x^{3/2}}\\)</span>","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f'(x) = \\dfrac{2}{x^{1/2}}\\)</span>","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(f'(x) = -\\dfrac{2}{\\sqrt{x}}\\)</span>","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado la derivada de f(x) = 4*x^(-1/2) aplicando rigurosamente límites.",
  incorrectMsg: "Incorrecto. Combinando numeradores queda 4<em>(sqrt(x) - sqrt(x+dx)) / [sqrt(x+dx)</em>sqrt(x)]. Racionalizando el numerador se obtiene 4<em>(x - (x+dx)) / [dx </em> sqrt(x+dx)<em>sqrt(x) </em> (sqrt(x) + sqrt(x+dx))]. Al simplificar y evaluar dx -> 0, queda -4 / [x <em> 2</em>sqrt(x)] = -2 / x^(3/2).",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría D: Ecuaciones de Rectas Tangentes y Visualización

En esta sección deduciremos la ecuación explícita $y - y_1 = m(x - x_1)$ de las rectas tangentes en puntos específicos y visualizaremos la aproximación lineal.


```{=html}
<div class="plotly html-widget html-fill-item" id="htmlwidget-ad0916d4fd7bb23524c9" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-ad0916d4fd7bb23524c9">{"x":{"visdat":{"34315b87d245":["function () ","plotlyVisDat"]},"cur_data":"34315b87d245","attrs":{"34315b87d245":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#0284C7","width":4},"name":"y = sqrt(x)","showlegend":true,"inherit":true},"34315b87d245.1":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#F59E0B","width":3,"dash":"dash"},"name":"Tangente en x = 1","showlegend":true,"inherit":true},"34315b87d245.2":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":1,"y":1,"type":"scatter","mode":"markers+text","marker":{"color":"#F59E0B","size":10},"text":"P(1, 1)","textposition":"bottom right","name":"Tangencia","showlegend":false,"inherit":true}},"layout":{"margin":{"b":40,"l":40,"t":50,"r":40},"title":{"text":"<b>Figura 2. Tangente a la Curva y = x<sup>1/2<\/sup> en P(1,1)<\/b>","font":{"family":"Outfit, sans-serif","size":15,"color":"#1E293B"}},"xaxis":{"domain":[0,1],"automargin":true,"title":"x","range":[0,4.2000000000000002],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"yaxis":{"domain":[0,1],"automargin":true,"title":"y","range":[0,2.5],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"plot_bgcolor":"#F8FAFC","paper_bgcolor":"#F8FAFC","hovermode":"closest","showlegend":true},"source":"A","config":{"modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"data":[{"x":[0.01,0.030050251256281406,0.050100502512562817,0.070150753768844221,0.090201005025125625,0.11025125628140703,0.13030150753768846,0.15035175879396986,0.17040201005025127,0.19045226130653267,0.21050251256281408,0.23055276381909548,0.25060301507537691,0.27065326633165832,0.29070351758793972,0.31075376884422112,0.33080402010050253,0.35085427135678393,0.37090452261306533,0.39095477386934674,0.41100502512562814,0.43105527638190955,0.45110552763819095,0.47115577889447235,0.49120603015075381,0.51125628140703516,0.53130653266331662,0.55135678391959797,0.57140703517587943,0.59145728643216078,0.61150753768844224,0.63155778894472359,0.65160804020100505,0.6716582914572865,0.69170854271356785,0.71175879396984931,0.73180904522613066,0.75185929648241212,0.77190954773869347,0.79195979899497493,0.81201005025125628,0.83206030150753774,0.85211055276381908,0.87216080402010054,0.89221105527638189,0.91226130653266335,0.9323115577889447,0.95236180904522616,0.97241206030150762,0.99246231155778897,1.0125125628140703,1.0325628140703518,1.0526130653266332,1.0726633165829147,1.0927135678391959,1.1127638190954774,1.1328140703517589,1.1528643216080403,1.1729145728643215,1.192964824120603,1.2130150753768845,1.2330653266331659,1.2531155778894472,1.2731658291457286,1.2932160804020101,1.3132663316582915,1.333316582914573,1.3533668341708542,1.3734170854271357,1.3934673366834172,1.4135175879396986,1.4335678391959799,1.4536180904522613,1.4736683417085428,1.4937185929648242,1.5137688442211055,1.5338190954773869,1.5538693467336684,1.5739195979899498,1.5939698492462311,1.6140201005025125,1.634070351758794,1.6541206030150755,1.6741708542713569,1.6942211055276382,1.7142713567839196,1.7343216080402011,1.7543718592964825,1.7744221105527638,1.7944723618090452,1.8145226130653267,1.8345728643216082,1.8546231155778894,1.8746733668341709,1.8947236180904523,1.9147738693467338,1.9348241206030152,1.9548743718592965,1.9749246231155779,1.9949748743718594,2.0150251256281404,2.0350753768844219,2.0551256281407033,2.0751758793969848,2.0952261306532662,2.1152763819095477,2.1353266331658292,2.1553768844221102,2.1754271356783916,2.1954773869346731,2.2155276381909546,2.235577889447236,2.2556281407035175,2.2756783919597989,2.2957286432160804,2.3157788944723618,2.3358291457286429,2.3558793969849243,2.3759296482412058,2.3959798994974872,2.4160301507537687,2.4360804020100502,2.4561306532663316,2.4761809045226131,2.4962311557788941,2.5162814070351756,2.536331658291457,2.5563819095477385,2.5764321608040199,2.5964824120603014,2.6165326633165829,2.6365829145728643,2.6566331658291458,2.6766834170854268,2.6967336683417082,2.7167839195979897,2.7368341708542712,2.7568844221105526,2.7769346733668341,2.7969849246231155,2.817035175879397,2.837085427135678,2.8571356783919595,2.8771859296482409,2.8972361809045224,2.9172864321608039,2.9373366834170853,2.9573869346733668,2.9774371859296482,2.9974874371859297,3.0175376884422107,3.0375879396984922,3.0576381909547736,3.0776884422110551,3.0977386934673365,3.117788944723618,3.1378391959798995,3.1578894472361809,3.1779396984924619,3.1979899497487434,3.2180402010050249,3.2380904522613063,3.2581407035175878,3.2781909547738692,3.2982412060301507,3.3182914572864322,3.3383417085427136,3.3583919597989946,3.3784422110552761,3.3984924623115575,3.418542713567839,3.4385929648241205,3.4586432160804019,3.4786934673366834,3.4987437185929648,3.5187939698492459,3.5388442211055273,3.5588944723618088,3.5789447236180902,3.5989949748743717,3.6190452261306532,3.6390954773869346,3.6591457286432161,3.6791959798994975,3.6992462311557786,3.71929648241206,3.7393467336683415,3.7593969849246229,3.7794472361809044,3.7994974874371858,3.8195477386934673,3.8395979899497488,3.8596482412060302,3.8796984924623112,3.8997487437185927,3.9197989949748742,3.9398492462311556,3.9598994974874371,3.9799497487437185,4],"y":[0.10000000000000001,0.17335008294281662,0.22383141538345955,0.26485987572458802,0.30033482153277802,0.33204104607925666,0.3609730011201509,0.38775218734904626,0.41279778348514817,0.43640836530310995,0.45880552804299785,0.48015910260984895,0.50060265188608111,0.52024346832195623,0.53916928472228431,0.55745292971175708,0.57515564858610446,0.59232952936417405,0.60901931218399419,0.62526376343855616,0.64109673616828544,0.65654800005933267,0.67164389942750979,0.6864078808510814,0.70086092069022787,0.71502187477519541,0.72890776691109327,0.74253402879571651,0.75591470099203617,0.76906260241423829,0.78198947415450692,0.79470610224454896,0.80722242300434455,0.81954761390494357,0.83169017230791409,0.84365798400172165,0.8554583831058824,0.86709820463567566,0.87858383079743363,0.88992123190481021,0.901116002660732,0.9121733944308712,0.92309834403698243,0.93389549951806738,0.94456924324073877,0.9551237126847304,0.96556281918316667,0.97589026485831187,0.98610955796073063,0.9962240267920609,1.0062368323680417,1.0161509799583681,1.0259693296227881,1.0356946058481307,1.0453294063782936,1.05487621031829,1.0643373855839879,1.0737151957609803,1.0830118064288687,1.0922292910010256,1.1013696361244414,1.1104347466795004,1.119426450415322,1.1283465022526231,1.1371965882827868,1.1459783294889532,1.1546932852123861,1.1633429563851128,1.1719287885478091,1.1804521746701206,1.1889144577889945,1.1973169334791769,1.2056608521687437,1.2139474213113775,1.2221778074260816,1.2303531380140849,1.2384745033618525,1.2465429582383707,1.2545595234941824,1.2625251875690366,1.2704409079144581,1.2783076123370283,1.286126200267717,1.2938975439621783,1.3016224896365451,1.3093018585429106,1.316936447988361,1.3245270323011467,1.332074363747296,1.3395791734007532,1.3470421719698782,1.3544640505829633,1.3618454815352179,1.3691871189995073,1.3764895997029736,1.3837535435715183,1.3909795543439936,1.3981682201578236,1.4053201141076641,1.4124357947786015,1.4195158067552966,1.426560681108386,1.4335709358593678,1.4405470764251285,1.4474895960431862,1.4543989761786646,1.4612756869139476,1.4681201873219065,1.4749329258235411,1.4817143405308166,1.4884648595754468,1.4951849014243142,1.5018748751821895,1.5085351808823682,1.5151662097658067,1.5217683445493146,1.5283419596833174,1.5348874215996835,1.5414050889500805,1.5478953128352988,1.5543584370259547,1.5607947981749715,1.567204726022204,1.573588543591562,1.579946567380965,1.5862791075454457,1.5925864680736983,1.598868946958361,1.6051268363602984,1.6113604227671416,1.6175699871463314,1.6237558050928915,1.6299181469721558,1.6360572780576561,1.6421734586643728,1.6482669442775311,1.6543379856771321,1.6603868290583832,1.6664137161481942,1.6724188843178958,1.6784025666923288,1.6843649922554429,1.6903063859525467,1.6962269687893308,1.7021269579277929,1.7080065667791806,1.7138660050940637,1.7197054790496444,1.7255251913344087,1.7313253412302176,1.7371061246919288,1.7428677344246442,1.7486103599586655,1.7543341877222409,1.7600394011121843,1.7657261805624387,1.7713947036106603,1.7770451449628906,1.7826776765563823,1.7882924676206471,1.7938896847367802,1.7994694918951268,1.8050320505513435,1.8105775196809082,1.816106055832134,1.8216178131777347,1.8271129435649875,1.8325915965645467,1.8380539195179439,1.8435000575838227,1.8489301537829488,1.8543443490420328,1.8597427822364043,1.8651255902315755,1.8704929079237282,1.8758448682791564,1.8811816023727022,1.8865032394252093,1.8918099068400318,1.8971017302386215,1.902378833495225,1.9076413387707174,1.9128893665455973,1.9181230356521703,1.9233424633059446,1.9285477651362593,1.933739055216174,1.9389164460916368,1.9440800488099517,1.9492299729475704,1.9543663266372215,1.9594892165944033,1.9645987481432514,1.9696950252418042,1.9747781505066824,1.9798482252371958,1.9849053494388984,1.9899496218466026,1.9949811399468713,2],"type":"scatter","mode":"lines","line":{"color":"#0284C7","width":4},"name":"y = sqrt(x)","showlegend":true,"marker":{"color":"rgba(31,119,180,1)","line":{"color":"rgba(31,119,180,1)"}},"error_y":{"color":"rgba(31,119,180,1)"},"error_x":{"color":"rgba(31,119,180,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[0.10000000000000001,0.13434343434343435,0.16868686868686869,0.20303030303030303,0.23737373737373738,0.27171717171717169,0.30606060606060603,0.34040404040404038,0.37474747474747472,0.40909090909090906,0.4434343434343434,0.47777777777777775,0.51212121212121209,0.54646464646464643,0.58080808080808077,0.61515151515151512,0.64949494949494946,0.6838383838383838,0.71818181818181814,0.75252525252525249,0.78686868686868683,0.82121212121212117,0.85555555555555551,0.88989898989898986,0.9242424242424242,0.95858585858585854,0.99292929292929288,1.0272727272727273,1.0616161616161617,1.095959595959596,1.1303030303030304,1.1646464646464647,1.1989898989898991,1.2333333333333334,1.2676767676767677,1.3020202020202021,1.3363636363636364,1.3707070707070708,1.4050505050505051,1.4393939393939394,1.4737373737373738,1.5080808080808081,1.5424242424242425,1.5767676767676768,1.6111111111111112,1.6454545454545455,1.6797979797979798,1.7141414141414142,1.7484848484848485,1.7828282828282829,1.8171717171717172,1.8515151515151516,1.8858585858585859,1.9202020202020202,1.9545454545454546,1.9888888888888889,2.0232323232323233,2.0575757575757576,2.091919191919192,2.1262626262626263,2.1606060606060606,2.194949494949495,2.2292929292929293,2.2636363636363637,2.297979797979798,2.3323232323232324,2.3666666666666667,2.401010101010101,2.4353535353535354,2.4696969696969697,2.5040404040404041,2.5383838383838384,2.5727272727272728,2.6070707070707071,2.6414141414141414,2.6757575757575758,2.7101010101010101,2.7444444444444445,2.7787878787878788,2.8131313131313131,2.8474747474747475,2.8818181818181818,2.9161616161616162,2.9505050505050505,2.9848484848484849,3.0191919191919192,3.0535353535353535,3.0878787878787879,3.1222222222222222,3.1565656565656566,3.1909090909090909,3.2252525252525253,3.2595959595959596,3.2939393939393939,3.3282828282828283,3.3626262626262626,3.396969696969697,3.4313131313131313,3.4656565656565657,3.5],"y":[0.55000000000000004,0.56717171717171722,0.58434343434343439,0.60151515151515156,0.61868686868686873,0.6358585858585859,0.65303030303030307,0.67020202020202024,0.68737373737373741,0.70454545454545459,0.72171717171717176,0.73888888888888893,0.7560606060606061,0.77323232323232327,0.79040404040404044,0.80757575757575761,0.82474747474747478,0.84191919191919196,0.85909090909090913,0.8762626262626263,0.89343434343434347,0.91060606060606064,0.92777777777777781,0.94494949494949498,0.96212121212121215,0.97929292929292933,0.9964646464646465,1.0136363636363637,1.0308080808080808,1.047979797979798,1.0651515151515152,1.0823232323232324,1.0994949494949495,1.1166666666666667,1.1338383838383839,1.151010101010101,1.1681818181818182,1.1853535353535354,1.2025252525252526,1.2196969696969697,1.2368686868686869,1.2540404040404041,1.2712121212121212,1.2883838383838384,1.3055555555555556,1.3227272727272728,1.3398989898989899,1.3570707070707071,1.3742424242424243,1.3914141414141414,1.4085858585858586,1.4257575757575758,1.442929292929293,1.4601010101010101,1.4772727272727273,1.4944444444444445,1.5116161616161616,1.5287878787878788,1.545959595959596,1.5631313131313131,1.5803030303030303,1.5974747474747475,1.6146464646464647,1.6318181818181818,1.648989898989899,1.6661616161616162,1.6833333333333333,1.7005050505050505,1.7176767676767677,1.7348484848484849,1.752020202020202,1.7691919191919192,1.7863636363636364,1.8035353535353535,1.8207070707070707,1.8378787878787879,1.8550505050505051,1.8722222222222222,1.8893939393939394,1.9065656565656566,1.9237373737373737,1.9409090909090909,1.9580808080808081,1.9752525252525253,1.9924242424242424,2.0095959595959596,2.026767676767677,2.0439393939393939,2.0611111111111109,2.0782828282828283,2.0954545454545457,2.1126262626262626,2.1297979797979796,2.146969696969697,2.1641414141414144,2.1813131313131313,2.1984848484848483,2.2156565656565657,2.2328282828282831,2.25],"type":"scatter","mode":"lines","line":{"color":"#F59E0B","width":3,"dash":"dash"},"name":"Tangente en x = 1","showlegend":true,"marker":{"color":"rgba(255,127,14,1)","line":{"color":"rgba(255,127,14,1)"}},"error_y":{"color":"rgba(255,127,14,1)"},"error_x":{"color":"rgba(255,127,14,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[1],"y":[1],"type":"scatter","mode":"markers+text","marker":{"color":"#F59E0B","size":10,"line":{"color":"rgba(44,160,44,1)"}},"text":"P(1, 1)","textposition":"bottom right","name":"Tangencia","showlegend":false,"error_y":{"color":"rgba(44,160,44,1)"},"error_x":{"color":"rgba(44,160,44,1)"},"line":{"color":"rgba(44,160,44,1)"},"xaxis":"x","yaxis":"y","frame":null}],"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ15_15"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ15_15",
  text: "<strong>Pregunta 15.</strong> Encuentre la ecuación explícita de la recta tangente a la curva <span class=\"math inline\">\\(f(x) = x^2 + 3\\)</span> en el punto <span class=\"math inline\">\\((1, 4)\\)</span> sabiendo que su pendiente instantánea en ese punto es <span class=\"math inline\">\\(f'(1) = 2\\)</span>:",
  answers: [{"text":"La ecuación es <span class=\"math inline\">\\(y = 2x + 2\\)</span>.","correct":true,"originalIndex":0},{"text":"La ecuación es <span class=\"math inline\">\\(y = 2x + 3\\)</span>.","correct":false,"originalIndex":1},{"text":"La ecuación es <span class=\"math inline\">\\(y = 4x\\)</span>.","correct":false,"originalIndex":2},{"text":"La ecuación es <span class=\"math inline\">\\(y = x^2 + 2x\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado la recta tangente y = 2x + 2.",
  incorrectMsg: "Incorrecto. Aplicando la fórmula de la recta punto-pendiente: y - 4 = 2(x - 1). Al desarrollar: y - 4 = 2x - 2, lo cual resulta en y = 2x + 2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ16_16"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ16_16",
  text: "<strong>Pregunta 16.</strong> Considere la función <span class=\"math inline\">\\(f(x) = \\sqrt{x}\\)</span> en el punto <span class=\"math inline\">\\((1, 1)\\)</span> como se ilustra en el gráfico superior (Figura 2). ¿Cuál es la ecuación de la recta tangente a la curva en este punto?",
  answers: [{"text":"La ecuación es <span class=\"math inline\">\\(y = \\dfrac{1}{2}x + \\dfrac{1}{2}\\)</span>, dado que la pendiente instantánea es <span class=\"math inline\">\\(f'(1) = \\dfrac{1}{2}\\)</span>.","correct":true,"originalIndex":0},{"text":"La ecuación es <span class=\"math inline\">\\(y = x + 1\\)</span>.","correct":false,"originalIndex":1},{"text":"La ecuación es <span class=\"math inline\">\\(y = \\dfrac{1}{2}x + 1\\)</span>.","correct":false,"originalIndex":2},{"text":"La ecuación es <span class=\"math inline\">\\(y = 2x - 1\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La ecuación de la tangente en P(1,1) es y = 0.5x + 0.5.",
  incorrectMsg: "Incorrecto. La pendiente es f'(1) = 1 / [2<em>sqrt(1)] = 1/2. Aplicando punto-pendiente: y - 1 = 1/2</em>(x - 1). Despejando: y = 1/2<em>x - 1/2 + 1 = 1/2</em>x + 1/2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ17_17"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ17_17",
  text: "<strong>Pregunta 17.</strong> Obtenga la ecuación de la recta tangente a la curva racional y lineal combinada <span class=\"math inline\">\\(f(x) = x + \\dfrac{4}{x}\\)</span> en el punto de coordenadas <span class=\"math inline\">\\((4, 5)\\)</span> calculando primero su derivada <span class=\"math inline\">\\(f'(x) = 1 - \\dfrac{4}{x^2}\\)</span>:",
  answers: [{"text":"La pendiente es <span class=\"math inline\">\\(f'(4) = \\dfrac{3}{4}\\)</span>, lo que da la recta tangente <span class=\"math inline\">\\(y = \\dfrac{3}{4}x + 2\\)</span>.","correct":true,"originalIndex":0},{"text":"La pendiente es <span class=\"math inline\">\\(f'(4) = 1\\)</span>, dando la recta tangente <span class=\"math inline\">\\(y = x + 1\\)</span>.","correct":false,"originalIndex":1},{"text":"La pendiente es <span class=\"math inline\">\\(f'(4) = 0\\)</span>, dando la recta tangente horizontal <span class=\"math inline\">\\(y = 5\\)</span>.","correct":false,"originalIndex":2},{"text":"La recta tangente es <span class=\"math inline\">\\(y = \\dfrac{3}{4}x - 2\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha determinado que la pendiente es 3/4 y la ecuación es y = 0.75x + 2.",
  incorrectMsg: "Incorrecto. Al evaluar x=4 en la derivada: f'(4) = 1 - 4/16 = 1 - 1/4 = 3/4. Aplicando punto-pendiente con (4,5): y - 5 = 3/4<em>(x - 4). Desarrollando: y - 5 = 3/4</em>x - 3, por lo que y = 3/4*x + 2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ18_18"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ18_18",
  text: "<strong>Pregunta 18.</strong> Determine la ecuación de la recta tangente a la curva racional <span class=\"math inline\">\\(f(x) = \\dfrac{1}{x+1}\\)</span> en su punto de intersección con el eje vertical <span class=\"math inline\">\\(y\\)</span>, el cual corresponde a <span class=\"math inline\">\\((0, 1)\\)</span>:",
  answers: [{"text":"La pendiente es <span class=\"math inline\">\\(f'(0) = -1\\)</span>, lo que resulta en la recta tangente <span class=\"math inline\">\\(y = -x + 1\\)</span>.","correct":true,"originalIndex":0},{"text":"La recta tangente es <span class=\"math inline\">\\(y = x + 1\\)</span>.","correct":false,"originalIndex":1},{"text":"La recta tangente es <span class=\"math inline\">\\(y = -x - 1\\)</span>.","correct":false,"originalIndex":2},{"text":"La recta tangente es <span class=\"math inline\">\\(y = -2x + 1\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La recta tangente es y = -x + 1, con pendiente -1.",
  incorrectMsg: "Incorrecto. La derivada es f'(x) = -1 / (x+1)^2. Al evaluar en x=0, f'(0) = -1. La ecuación punto-pendiente es y - 1 = -1(x - 0), lo que resulta en y = -x + 1.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría E: Rectas Tangentes Paralelas y Tangentes desde Puntos Externos

Analizaremos problemas de optimización geométrica relativos a paralelismo y tangentes cruzadas que provienen de puntos exteriores a las curvas.


```{=html}
<div class="plotly html-widget html-fill-item" id="htmlwidget-ae725222eaad76010457" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-ae725222eaad76010457">{"x":{"visdat":{"34316019f0ae":["function () ","plotlyVisDat"]},"cur_data":"34316019f0ae","attrs":{"34316019f0ae":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#4F46E5","width":4},"name":"Parábola 4x - x^2","showlegend":true,"inherit":true},"34316019f0ae.1":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#DC2626","width":3},"name":"Tangente 1 (y = 2x+1)","showlegend":true,"inherit":true},"34316019f0ae.2":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#059669","width":3},"name":"Tangente 2 (y = -2x+9)","showlegend":true,"inherit":true},"34316019f0ae.3":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":2,"y":5,"type":"scatter","mode":"markers+text","marker":{"color":"#7C3AED","size":11,"symbol":"diamond"},"text":"P(2, 5) [Ext]","textposition":"top center","name":"Punto Externo","showlegend":true,"inherit":true},"34316019f0ae.4":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":[1,3],"y":[3,3],"type":"scatter","mode":"markers","marker":{"color":"#F59E0B","size":8},"name":"Puntos de Tangencia","showlegend":false,"inherit":true}},"layout":{"margin":{"b":40,"l":40,"t":50,"r":40},"title":{"text":"<b>Figura 3. Rectas Tangentes Cruzadas desde el Punto P(2,5)<\/b>","font":{"family":"Outfit, sans-serif","size":15,"color":"#1E293B"}},"xaxis":{"domain":[0,1],"automargin":true,"title":"x","range":[-0.5,4.5],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"yaxis":{"domain":[0,1],"automargin":true,"title":"y","range":[-1,6],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"plot_bgcolor":"#F8FAFC","paper_bgcolor":"#F8FAFC","hovermode":"closest","showlegend":true},"source":"A","config":{"modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"data":[{"x":[-0.5,-0.46644295302013422,-0.43288590604026844,-0.39932885906040272,-0.36577181208053688,-0.33221476510067116,-0.29865771812080538,-0.2651006711409396,-0.23154362416107382,-0.19798657718120805,-0.16442953020134227,-0.13087248322147649,-0.097315436241610764,-0.063758389261744985,-0.030201342281879207,0.0033557046979866278,0.036912751677852351,0.070469798657718075,0.10402684563758391,0.13758389261744963,0.17114093959731547,0.20469798657718119,0.23825503355704702,0.27181208053691275,0.30536912751677847,0.33892617449664431,0.37248322147651003,0.40604026845637586,0.43959731543624159,0.47315436241610742,0.50671140939597326,0.54026845637583887,0.5738255033557047,0.60738255033557054,0.64093959731543615,0.67449664429530198,0.70805369127516782,0.74161073825503365,0.77516778523489926,0.8087248322147651,0.84228187919463093,0.87583892617449655,0.90939597315436238,0.94295302013422821,0.97651006711409405,1.0100671140939597,1.0436241610738255,1.0771812080536913,1.1107382550335569,1.1442953020134228,1.1778523489932886,1.2114093959731544,1.2449664429530201,1.2785234899328859,1.3120805369127517,1.3456375838926176,1.3791946308724832,1.412751677852349,1.4463087248322148,1.4798657718120805,1.5134228187919465,1.5469798657718119,1.5805369127516777,1.6140939597315436,1.6476510067114094,1.6812080536912752,1.7147651006711411,1.7483221476510069,1.7818791946308723,1.8154362416107381,1.848993288590604,1.8825503355704698,1.9161073825503356,1.9496644295302015,1.9832214765100673,2.0167785234899327,2.0503355704697985,2.0838926174496644,2.1174496644295302,2.151006711409396,2.1845637583892619,2.2181208053691277,2.2516778523489931,2.2852348993288589,2.3187919463087248,2.3523489932885906,2.3859060402684564,2.4194630872483223,2.4530201342281881,2.4865771812080535,2.5201342281879193,2.5536912751677852,2.587248322147651,2.6208053691275168,2.6543624161073827,2.6879194630872485,2.7214765100671139,2.7550335570469797,2.7885906040268456,2.8221476510067114,2.8557046979865772,2.8892617449664431,2.9228187919463089,2.9563758389261747,2.9899328859060401,3.023489932885906,3.0570469798657718,3.0906040268456376,3.1241610738255035,3.1577181208053693,3.1912751677852351,3.2248322147651005,3.2583892617449663,3.2919463087248322,3.325503355704698,3.3590604026845639,3.3926174496644297,3.4261744966442955,3.4597315436241609,3.4932885906040267,3.526845637583893,3.5604026845637584,3.5939597315436238,3.6275167785234901,3.6610738255033555,3.6946308724832218,3.7281879194630871,3.7617449664429534,3.7953020134228188,3.8288590604026842,3.8624161073825505,3.8959731543624159,3.9295302013422821,3.9630872483221475,3.9966442953020138,4.0302013422818792,4.0637583892617446,4.0973154362416109,4.1308724832214763,4.1644295302013425,4.1979865771812079,4.2315436241610742,4.2651006711409396,4.298657718120805,4.3322147651006713,4.3657718120805367,4.3993288590604029,4.4328859060402683,4.4664429530201346,4.5],"y":[-2.25,-2.0833408405026801,-1.9189338318093778,-1.7567789739200939,-1.5968762668348271,-1.4392257105535788,-1.283827305076348,-1.130681050403135,-0.97978694653393994,-0.83114499346876258,-0.6847551912076032,-0.54061753975046156,-0.39873203909733806,-0.25909868924823215,-0.12171749020314405,0.013411558037926421,0.14628845547497862,0.27691320210801296,0.4052857979370299,0.53140624296202865,0.65527453718300988,0.7768906805999729,0.89625467321291852,1.0133665150218458,1.1282262060267554,1.2408337462276475,1.3511891356245214,1.4592923742173776,1.5651434620062159,1.6687423989910366,1.7700891851718394,1.8691838205486238,1.9660263051213909,2.0606166388901404,2.1529548218548711,2.2430408540155846,2.3308747353722805,2.4164564659249583,2.4997860456736181,2.5808634746182606,2.6596887527588846,2.736261880095491,2.8105828566280797,2.8826516823566508,2.9524683572812038,3.0200328814017388,3.0853452547182556,3.1484054772307557,3.2092135489392368,3.2677694698437008,3.3240732399441466,3.3781248592405748,3.4299243277329849,3.4794716454213774,3.5267668123057518,3.5718098283861091,3.6146006936624477,3.6551394081347688,3.6934259718030722,3.7294603846673571,3.7632426467276252,3.7947727579838744,3.8240507184361063,3.8510765280843207,3.8758501869285169,3.8983716949686951,3.9186410522048556,3.9366582586369985,3.9524233142651233,3.96593621908923,3.9771969731093195,3.986205576325391,3.9929620287374443,3.99746633034548,3.9997184811494977,3.9997184811494977,3.99746633034548,3.9929620287374439,3.986205576325391,3.9771969731093195,3.9659362190892304,3.9524233142651228,3.9366582586369985,3.9186410522048556,3.8983716949686951,3.8758501869285169,3.8510765280843202,3.8240507184361068,3.7947727579838748,3.7632426467276252,3.7294603846673571,3.6934259718030722,3.6551394081347688,3.6146006936624477,3.5718098283861082,3.5267668123057518,3.4794716454213779,3.4299243277329854,3.3781248592405753,3.3240732399441466,3.2677694698437012,3.2092135489392373,3.1484054772307548,3.0853452547182556,3.0200328814017396,2.9524683572812034,2.8826516823566504,2.8105828566280806,2.7362618800954905,2.6596887527588837,2.5808634746182602,2.4997860456736181,2.4164564659249592,2.3308747353722801,2.2430408540155842,2.1529548218548715,2.0606166388901404,1.9660263051213906,1.8691838205486242,1.7700891851718392,1.6687423989910357,1.5651434620062155,1.4592923742173785,1.3511891356245211,1.2408337462276489,1.1282262060267545,1.0133665150218469,0.8962546732129173,0.77689068059997268,0.65527453718301132,0.53140624296202787,0.40528579793703123,0.27691320210801251,0.14628845547497882,0.01341155803792482,-0.12171749020314238,-0.25909868924822987,-0.39873203909733945,-0.54061753975046045,-0.68475519120760353,-0.83114499346876158,-0.97978694653394172,-1.1306810504031333,-1.2838273050763469,-1.4392257105535791,-1.5968762668348262,-1.7567789739200954,-1.918933831809376,-2.0833408405026823,-2.25],"type":"scatter","mode":"lines","line":{"color":"#4F46E5","width":4},"name":"Parábola 4x - x^2","showlegend":true,"marker":{"color":"rgba(31,119,180,1)","line":{"color":"rgba(31,119,180,1)"}},"error_y":{"color":"rgba(31,119,180,1)"},"error_x":{"color":"rgba(31,119,180,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[-0.20000000000000001,-0.17272727272727273,-0.14545454545454545,-0.11818181818181819,-0.090909090909090912,-0.06363636363636363,-0.036363636363636376,-0.0090909090909090939,0.018181818181818188,0.04545454545454547,0.072727272727272751,0.10000000000000003,0.12727272727272726,0.15454545454545454,0.18181818181818182,0.20909090909090911,0.23636363636363639,0.26363636363636367,0.29090909090909095,0.31818181818181818,0.34545454545454551,0.37272727272727274,0.40000000000000008,0.4272727272727273,0.45454545454545453,0.48181818181818187,0.50909090909090904,0.53636363636363638,0.56363636363636371,0.59090909090909105,0.61818181818181817,0.6454545454545455,0.67272727272727284,0.69999999999999996,0.72727272727272729,0.75454545454545463,0.78181818181818197,0.8090909090909093,0.83636363636363642,0.86363636363636376,0.89090909090909109,0.91818181818181821,0.94545454545454555,0.97272727272727288,1.0000000000000002,1.0272727272727273,1.0545454545454547,1.081818181818182,1.1090909090909091,1.1363636363636365,1.1636363636363638,1.1909090909090911,1.2181818181818183,1.2454545454545456,1.2727272727272729,1.3000000000000003,1.3272727272727274,1.3545454545454547,1.3818181818181821,1.4090909090909092,1.4363636363636365,1.4636363636363638,1.4909090909090912,1.5181818181818183,1.5454545454545456,1.572727272727273,1.6000000000000001,1.6272727272727274,1.6545454545454548,1.6818181818181821,1.7090909090909092,1.7363636363636366,1.7636363636363639,1.790909090909091,1.8181818181818186,1.8454545454545455,1.8727272727272728,1.9000000000000001,1.9272727272727275,1.9545454545454548,1.9818181818181821,2.0090909090909093,2.0363636363636362,2.0636363636363635,2.0909090909090908,2.1181818181818182,2.1454545454545455,2.1727272727272728,2.2000000000000002,2.2272727272727271,2.2545454545454544,2.2818181818181817,2.3090909090909091,2.3363636363636364,2.3636363636363638,2.3909090909090911,2.418181818181818,2.4454545454545453,2.4727272727272727,2.5],"y":[0.59999999999999998,0.65454545454545454,0.70909090909090911,0.76363636363636367,0.81818181818181812,0.8727272727272728,0.92727272727272725,0.98181818181818181,1.0363636363636364,1.0909090909090908,1.1454545454545455,1.2000000000000002,1.2545454545454544,1.3090909090909091,1.3636363636363638,1.4181818181818182,1.4727272727272727,1.5272727272727273,1.581818181818182,1.6363636363636362,1.6909090909090909,1.7454545454545456,1.8000000000000003,1.8545454545454545,1.9090909090909092,1.9636363636363638,2.0181818181818181,2.0727272727272728,2.1272727272727274,2.1818181818181821,2.2363636363636363,2.290909090909091,2.3454545454545457,2.3999999999999999,2.4545454545454546,2.5090909090909093,2.5636363636363639,2.6181818181818186,2.6727272727272728,2.7272727272727275,2.7818181818181822,2.8363636363636364,2.8909090909090911,2.9454545454545458,3.0000000000000004,3.0545454545454547,3.1090909090909093,3.163636363636364,3.2181818181818183,3.2727272727272729,3.3272727272727276,3.3818181818181823,3.4363636363636365,3.4909090909090912,3.5454545454545459,3.6000000000000005,3.6545454545454548,3.7090909090909094,3.7636363636363641,3.8181818181818183,3.872727272727273,3.9272727272727277,3.9818181818181824,4.036363636363637,4.0909090909090917,4.1454545454545464,4.2000000000000002,4.2545454545454549,4.3090909090909095,4.3636363636363642,4.418181818181818,4.4727272727272727,4.5272727272727273,4.581818181818182,4.6363636363636367,4.6909090909090914,4.745454545454546,4.8000000000000007,4.8545454545454554,4.9090909090909101,4.9636363636363647,5.0181818181818185,5.0727272727272723,5.127272727272727,5.1818181818181817,5.2363636363636363,5.290909090909091,5.3454545454545457,5.4000000000000004,5.4545454545454541,5.5090909090909088,5.5636363636363635,5.6181818181818182,5.6727272727272728,5.7272727272727275,5.7818181818181822,5.836363636363636,5.8909090909090907,5.9454545454545453,6],"type":"scatter","mode":"lines","line":{"color":"#DC2626","width":3},"name":"Tangente 1 (y = 2x+1)","showlegend":true,"marker":{"color":"rgba(255,127,14,1)","line":{"color":"rgba(255,127,14,1)"}},"error_y":{"color":"rgba(255,127,14,1)"},"error_x":{"color":"rgba(255,127,14,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[1.5,1.5272727272727273,1.5545454545454545,1.5818181818181818,1.6090909090909091,1.6363636363636365,1.6636363636363636,1.6909090909090909,1.7181818181818183,1.7454545454545456,1.7727272727272727,1.8,1.8272727272727272,1.8545454545454545,1.8818181818181818,1.9090909090909092,1.9363636363636365,1.9636363636363636,1.990909090909091,2.0181818181818181,2.0454545454545454,2.0727272727272728,2.1000000000000001,2.1272727272727274,2.1545454545454543,2.1818181818181817,2.209090909090909,2.2363636363636363,2.2636363636363637,2.290909090909091,2.3181818181818183,2.3454545454545457,2.372727272727273,2.3999999999999999,2.4272727272727272,2.4545454545454546,2.4818181818181819,2.5090909090909093,2.5363636363636362,2.5636363636363635,2.5909090909090908,2.6181818181818182,2.6454545454545455,2.6727272727272728,2.7000000000000002,2.7272727272727275,2.7545454545454549,2.7818181818181822,2.8090909090909091,2.8363636363636364,2.8636363636363638,2.8909090909090911,2.918181818181818,2.9454545454545453,2.9727272727272727,3,3.0272727272727273,3.0545454545454547,3.081818181818182,3.1090909090909093,3.1363636363636367,3.163636363636364,3.1909090909090914,3.2181818181818183,3.2454545454545456,3.2727272727272729,3.2999999999999998,3.3272727272727272,3.3545454545454545,3.3818181818181818,3.4090909090909092,3.4363636363636365,3.4636363636363638,3.4909090909090912,3.5181818181818185,3.5454545454545454,3.5727272727272728,3.6000000000000001,3.6272727272727274,3.6545454545454548,3.6818181818181821,3.7090909090909094,3.7363636363636363,3.7636363636363637,3.790909090909091,3.8181818181818183,3.8454545454545457,3.872727272727273,3.9000000000000004,3.9272727272727272,3.9545454545454546,3.9818181818181819,4.0090909090909097,4.036363636363637,4.0636363636363644,4.0909090909090917,4.1181818181818182,4.1454545454545455,4.1727272727272728,4.2000000000000002],"y":[6,5.9454545454545453,5.8909090909090907,5.836363636363636,5.7818181818181813,5.7272727272727266,5.6727272727272728,5.6181818181818182,5.5636363636363635,5.5090909090909088,5.454545454545455,5.4000000000000004,5.3454545454545457,5.290909090909091,5.2363636363636363,5.1818181818181817,5.127272727272727,5.0727272727272723,5.0181818181818176,4.9636363636363638,4.9090909090909092,4.8545454545454545,4.7999999999999998,4.7454545454545451,4.6909090909090914,4.6363636363636367,4.581818181818182,4.5272727272727273,4.4727272727272727,4.418181818181818,4.3636363636363633,4.3090909090909086,4.254545454545454,4.2000000000000002,4.1454545454545455,4.0909090909090908,4.0363636363636362,3.9818181818181815,3.9272727272727277,3.872727272727273,3.8181818181818183,3.7636363636363637,3.709090909090909,3.6545454545454543,3.5999999999999996,3.545454545454545,3.4909090909090903,3.4363636363636356,3.3818181818181818,3.3272727272727272,3.2727272727272725,3.2181818181818178,3.163636363636364,3.1090909090909093,3.0545454545454547,3,2.9454545454545453,2.8909090909090907,2.836363636363636,2.7818181818181813,2.7272727272727266,2.672727272727272,2.6181818181818173,2.5636363636363635,2.5090909090909088,2.4545454545454541,2.4000000000000004,2.3454545454545457,2.290909090909091,2.2363636363636363,2.1818181818181817,2.127272727272727,2.0727272727272723,2.0181818181818176,1.963636363636363,1.9090909090909092,1.8545454545454545,1.7999999999999998,1.7454545454545451,1.6909090909090905,1.6363636363636358,1.5818181818181811,1.5272727272727273,1.4727272727272727,1.418181818181818,1.3636363636363633,1.3090909090909086,1.254545454545454,1.1999999999999993,1.1454545454545455,1.0909090909090908,1.0363636363636362,0.98181818181818059,0.92727272727272592,0.87272727272727124,0.81818181818181657,0.76363636363636367,0.70909090909090899,0.65454545454545432,0.59999999999999964],"type":"scatter","mode":"lines","line":{"color":"#059669","width":3},"name":"Tangente 2 (y = -2x+9)","showlegend":true,"marker":{"color":"rgba(44,160,44,1)","line":{"color":"rgba(44,160,44,1)"}},"error_y":{"color":"rgba(44,160,44,1)"},"error_x":{"color":"rgba(44,160,44,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[2],"y":[5],"type":"scatter","mode":"markers+text","marker":{"color":"#7C3AED","size":11,"symbol":"diamond","line":{"color":"rgba(214,39,40,1)"}},"text":"P(2, 5) [Ext]","textposition":"top center","name":"Punto Externo","showlegend":true,"error_y":{"color":"rgba(214,39,40,1)"},"error_x":{"color":"rgba(214,39,40,1)"},"line":{"color":"rgba(214,39,40,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[1,3],"y":[3,3],"type":"scatter","mode":"markers","marker":{"color":"#F59E0B","size":8,"line":{"color":"rgba(148,103,189,1)"}},"name":"Puntos de Tangencia","showlegend":false,"error_y":{"color":"rgba(148,103,189,1)"},"error_x":{"color":"rgba(148,103,189,1)"},"line":{"color":"rgba(148,103,189,1)"},"xaxis":"x","yaxis":"y","frame":null}],"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ19_19"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ19_19",
  text: "<strong>Pregunta 19.</strong> Determine en qué punto la recta tangente a la curva <span class=\"math inline\">\\(f(x) = x^2\\)</span> es paralela a la recta de referencia <span class=\"math inline\">\\(2x - y + 1 = 0\\)</span>, y proporcione la ecuación de dicha recta tangente:",
  answers: [{"text":"La pendiente de referencia es <span class=\"math inline\">\\(m=2\\)</span>. Al resolver <span class=\"math inline\">\\(f'(x) = 2x = 2\\)</span>, se obtiene el punto de tangencia <span class=\"math inline\">\\((1, 1)\\)</span>, cuya recta tangente paralela es <span class=\"math inline\">\\(y = 2x - 1\\)</span>.","correct":true,"originalIndex":0},{"text":"El punto de tangencia es <span class=\"math inline\">\\((2, 4)\\)</span> y la recta tangente es <span class=\"math inline\">\\(y = 2x\\)</span>.","correct":false,"originalIndex":1},{"text":"El punto de tangencia es <span class=\"math inline\">\\((1, 1)\\)</span> y la recta tangente es <span class=\"math inline\">\\(y = 2x + 1\\)</span>.","correct":false,"originalIndex":2},{"text":"El punto de tangencia es <span class=\"math inline\">\\((0.5, 0.25)\\)</span> y la recta tangente es <span class=\"math inline\">\\(y = 2x - 0.75\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! El punto de tangencia es (1,1) y su recta paralela es y = 2x - 1.",
  incorrectMsg: "Incorrecto. La recta dada es y = 2x + 1, con pendiente m = 2. Para que la tangente sea paralela, la derivada f'(x) = 2x debe valer 2, lo que da x = 1, y = 1. La ecuación de la tangente es y - 1 = 2(x - 1), o sea y = 2x - 1.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ20_20"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ20_20",
  text: "<strong>Pregunta 20.</strong> Encuentre la ecuación de la(s) recta(s) tangente(s) a la curva cúbica <span class=\"math inline\">\\(f(x) = x^3\\)</span> que son paralelas a la recta dada <span class=\"math inline\">\\(3x - y + 1 = 0\\)</span>:",
  answers: [{"text":"La pendiente de referencia es <span class=\"math inline\">\\(m=3\\)</span>. Al resolver <span class=\"math inline\">\\(f'(x) = 3x^2 = 3\\)</span> se obtienen los puntos <span class=\"math inline\">\\((1, 1)\\)</span> y <span class=\"math inline\">\\((-1, -1)\\)</span>, dando las rectas tangentes paralelas <span class=\"math inline\">\\(y = 3x - 2\\)</span> y <span class=\"math inline\">\\(y = 3x + 2\\)</span>.","correct":true,"originalIndex":0},{"text":"Solo hay una recta paralela y es la recta tangente <span class=\"math inline\">\\(y = 3x\\)</span> en el origen.","correct":false,"originalIndex":1},{"text":"Las rectas son <span class=\"math inline\">\\(y = 3x - 1\\)</span> y <span class=\"math inline\">\\(y = 3x + 1\\)</span>.","correct":false,"originalIndex":2},{"text":"La recta paralela es <span class=\"math inline\">\\(y = 3x - 3\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Al ser una curva cúbica, existen dos puntos simétricos con pendiente igual a 3.",
  incorrectMsg: "Incorrecto. La pendiente requerida es m = 3. De f'(x) = 3x^2 = 3, resulta x = 1 o x = -1. Para x = 1, y = 1, la tangente es y - 1 = 3(x - 1) => y = 3x - 2. Para x = -1, y = -1, la tangente es y - (-1) = 3(x - (-1)) => y = 3x + 2.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ21_21"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ21_21",
  text: "<strong>Pregunta 21.</strong> Estudie detenidamente la Figura 3. Se pide encontrar las ecuaciones de las dos rectas tangentes a la parábola <span class=\"math inline\">\\(f(x) = 4x - x^2\\)</span> que pasan por el punto externo elevado <span class=\"math inline\">\\(P(2, 5)\\)</span> (que no pertenece a la curva). ¿Cuáles son sus ecuaciones explícitas?",
  answers: [{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = 2x + 1\\)</span> y <span class=\"math inline\">\\(y = -2x + 9\\)</span>, que se cruzan exactamente en el punto externo <span class=\"math inline\">\\((2, 5)\\)</span>.","correct":true,"originalIndex":0},{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = 4x\\)</span> y <span class=\"math inline\">\\(y = -4x + 16\\)</span>.","correct":false,"originalIndex":1},{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = 2x - 1\\)</span> y <span class=\"math inline\">\\(y = -2x + 5\\)</span>.","correct":false,"originalIndex":2},{"text":"Las rectas son horizontales y verticales correspondientes a <span class=\"math inline\">\\(y = 4\\)</span> y <span class=\"math inline\">\\(x = 2\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Los valores de pendiente m = 2 y m = -2 corresponden a las rectas tangentes y = 2x + 1 y y = -2x + 9.",
  incorrectMsg: "Incorrecto. Las rectas tangentes que pasan por (2,5) tienen la forma y - 5 = m(x - 2) => y = mx + 5 - 2m. Igualando con la parábola: mx + 5 - 2m = 4x - x^2 => x^2 + (m-4)x + (5-2m) = 0. Para que sea tangente, el discriminante debe ser cero: (m-4)^2 - 4(5-2m) = 0 => m^2 - 8m + 16 - 20 + 8m = 0 => m^2 - 4 = 0 => m = 2 o m = -2. Sustituyendo se obtienen y = 2x + 1 y y = -2x + 9.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ22_22"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ22_22",
  text: "<strong>Pregunta 22.</strong> Halle las ecuaciones de las dos rectas tangentes a la parábola <span class=\"math inline\">\\(f(x) = x^2\\)</span> que pasan por el punto externo <span class=\"math inline\">\\(P(1, -3)\\)</span>:",
  answers: [{"text":"Al plantear <span class=\"math inline\">\\(y - (-3) = m(x - 1)\\)</span> y resolver la tangencia con la curva, se obtienen las pendientes <span class=\"math inline\">\\(m_1 = -2\\)</span> en el punto <span class=\"math inline\">\\((-1,1)\\)</span> y <span class=\"math inline\">\\(m_2 = 6\\)</span> en el punto <span class=\"math inline\">\\((3,9)\\)</span>. Las ecuaciones son <span class=\"math inline\">\\(y = -2x - 1\\)</span> y <span class=\"math inline\">\\(y = 6x - 9\\)</span>.","correct":true,"originalIndex":0},{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = -2x + 1\\)</span> y <span class=\"math inline\">\\(y = 6x - 5\\)</span>.","correct":false,"originalIndex":1},{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = x - 4\\)</span> y <span class=\"math inline\">\\(y = -3x\\)</span>.","correct":false,"originalIndex":2},{"text":"Las ecuaciones son <span class=\"math inline\">\\(y = -4x + 1\\)</span> y <span class=\"math inline\">\\(y = 4x - 7\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Las dos rectas tangentes son y = 6x - 9 y y = -2x - 1.",
  incorrectMsg: "Incorrecto. Planteando y = mx - m - 3 e igualando con x^2: x^2 - mx + (m+3) = 0. Discriminante nulo: m^2 - 4(m+3) = 0 => m^2 - 4m - 12 = 0 => (m-6)(m+2) = 0. Las pendientes son m = 6 (punto x = 3, y = 9) y m = -2 (punto x = -1, y = 1). Las rectas son y = 6x - 9 y y = -2x - 1.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría F: Relación Gráfica entre $f$ y $f'$

En esta sección, analizaremos el emparejamiento conceptual entre el trazo de la función y la forma correspondiente de su derivada.


```{=html}
<div class="plotly html-widget html-fill-item" id="htmlwidget-b669554aed2acf3a53e8" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-b669554aed2acf3a53e8">{"x":{"visdat":{"3431681d88cf":["function () ","plotlyVisDat"]},"cur_data":"3431681d88cf","attrs":{"3431681d88cf":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#2563EB","width":4},"name":"f(x) = x^2 (Parábola)","showlegend":true,"inherit":true},"3431681d88cf.1":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#DC2626","width":3,"dash":"dash"},"name":"f'(x) = 2x (Lineal)","showlegend":true,"inherit":true}},"layout":{"margin":{"b":40,"l":40,"t":50,"r":40},"title":{"text":"<b>Figura 4. Relación Gráfica entre f(x) y su Derivada f'(x)<\/b>","font":{"family":"Outfit, sans-serif","size":15,"color":"#1E293B"}},"xaxis":{"domain":[0,1],"automargin":true,"title":"x","range":[-2.2000000000000002,2.2000000000000002],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"yaxis":{"domain":[0,1],"automargin":true,"title":"y","range":[-4.5,4.5],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"plot_bgcolor":"#F8FAFC","paper_bgcolor":"#F8FAFC","hovermode":"closest","showlegend":true},"source":"A","config":{"modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"data":[{"x":[-2,-1.9595959595959596,-1.9191919191919191,-1.8787878787878789,-1.8383838383838385,-1.797979797979798,-1.7575757575757576,-1.7171717171717171,-1.6767676767676767,-1.6363636363636362,-1.595959595959596,-1.5555555555555556,-1.5151515151515151,-1.4747474747474747,-1.4343434343434343,-1.393939393939394,-1.3535353535353534,-1.3131313131313131,-1.2727272727272727,-1.2323232323232323,-1.1919191919191918,-1.1515151515151514,-1.1111111111111112,-1.0707070707070705,-1.0303030303030303,-0.98989898989898983,-0.94949494949494939,-0.90909090909090895,-0.86868686868686851,-0.82828282828282829,-0.78787878787878785,-0.7474747474747474,-0.70707070707070696,-0.66666666666666652,-0.62626262626262608,-0.58585858585858563,-0.54545454545454541,-0.50505050505050497,-0.46464646464646453,-0.42424242424242409,-0.38383838383838365,-0.3434343434343432,-0.30303030303030298,-0.26262626262626254,-0.2222222222222221,-0.18181818181818166,-0.14141414141414121,-0.10101010101010077,-0.060606060606060552,-0.02020202020202011,0.020202020202020332,0.060606060606060996,0.10101010101010122,0.14141414141414144,0.1818181818181821,0.22222222222222232,0.26262626262626299,0.30303030303030321,0.34343434343434343,0.38383838383838409,0.42424242424242431,0.46464646464646497,0.50505050505050519,0.54545454545454586,0.58585858585858608,0.6262626262626263,0.66666666666666696,0.70707070707070718,0.74747474747474785,0.78787878787878807,0.82828282828282873,0.86868686868686895,0.90909090909090917,0.94949494949494984,0.98989898989899006,1.0303030303030307,1.0707070707070709,1.1111111111111112,1.1515151515151518,1.191919191919192,1.2323232323232327,1.2727272727272729,1.3131313131313136,1.3535353535353538,1.393939393939394,1.4343434343434347,1.4747474747474749,1.5151515151515156,1.5555555555555558,1.5959595959595965,1.6363636363636367,1.6767676767676769,1.7171717171717176,1.7575757575757578,1.7979797979797985,1.8383838383838387,1.8787878787878789,1.9191919191919196,1.9595959595959598,2],"y":[4,3.8400163248648096,3.6832976226915619,3.5298438934802574,3.3796551372308952,3.2327313539434752,3.089072543617998,2.9486787062544635,2.8115498418528717,2.6776859504132227,2.5470870319355168,2.4197530864197532,2.2956841138659319,2.1748801142740537,2.0573410876441178,1.9430670339761251,1.832057953270074,1.7243138455259668,1.6198347107438016,1.5186205489235791,1.4206713600652991,1.3259871441689621,1.2345679012345681,1.1464136312621156,1.061524334251607,0.97990001020304041,0.90154065911641645,0.82644628099173523,0.75461687582899672,0.68605244362820117,0.62075298438934801,0.55871849811243735,0.49994898479746946,0.44444444444444425,0.39220487705336166,0.34323028262422178,0.29752066115702475,0.25507601265177016,0.21589633710845821,0.17998163452708893,0.14733190490766235,0.11794714825017839,0.091827364554637247,0.068972553821038618,0.049382716049382658,0.03305785123966936,0.019997959391898728,0.010203040506070762,0.0036730945821854847,0.00040812162024282867,0.00040812162024283762,0.0036730945821855385,0.01020304050607085,0.019997959391898794,0.033057851239669526,0.049382716049382762,0.068972553821038854,0.091827364554637386,0.11794714825017855,0.14733190490766268,0.17998163452708912,0.21589633710845862,0.25507601265177038,0.29752066115702525,0.34323028262422228,0.39220487705336193,0.44444444444444486,0.4999489847974698,0.55871849811243801,0.62075298438934834,0.68605244362820195,0.7546168758289975,0.82644628099173567,0.90154065911641734,0.97990001020304085,1.0615243342516079,1.1464136312621167,1.2345679012345681,1.325987144168963,1.4206713600652998,1.5186205489235802,1.6198347107438023,1.7243138455259679,1.8320579532700751,1.9430670339761251,2.0573410876441192,2.1748801142740541,2.2956841138659332,2.4197530864197541,2.5470870319355186,2.677685950413224,2.8115498418528726,2.9486787062544653,3.0890725436179989,3.232731353943477,3.3796551372308961,3.5298438934802574,3.6832976226915637,3.8400163248648105,4],"type":"scatter","mode":"lines","line":{"color":"#2563EB","width":4},"name":"f(x) = x^2 (Parábola)","showlegend":true,"marker":{"color":"rgba(31,119,180,1)","line":{"color":"rgba(31,119,180,1)"}},"error_y":{"color":"rgba(31,119,180,1)"},"error_x":{"color":"rgba(31,119,180,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[-2,-1.9595959595959596,-1.9191919191919191,-1.8787878787878789,-1.8383838383838385,-1.797979797979798,-1.7575757575757576,-1.7171717171717171,-1.6767676767676767,-1.6363636363636362,-1.595959595959596,-1.5555555555555556,-1.5151515151515151,-1.4747474747474747,-1.4343434343434343,-1.393939393939394,-1.3535353535353534,-1.3131313131313131,-1.2727272727272727,-1.2323232323232323,-1.1919191919191918,-1.1515151515151514,-1.1111111111111112,-1.0707070707070705,-1.0303030303030303,-0.98989898989898983,-0.94949494949494939,-0.90909090909090895,-0.86868686868686851,-0.82828282828282829,-0.78787878787878785,-0.7474747474747474,-0.70707070707070696,-0.66666666666666652,-0.62626262626262608,-0.58585858585858563,-0.54545454545454541,-0.50505050505050497,-0.46464646464646453,-0.42424242424242409,-0.38383838383838365,-0.3434343434343432,-0.30303030303030298,-0.26262626262626254,-0.2222222222222221,-0.18181818181818166,-0.14141414141414121,-0.10101010101010077,-0.060606060606060552,-0.02020202020202011,0.020202020202020332,0.060606060606060996,0.10101010101010122,0.14141414141414144,0.1818181818181821,0.22222222222222232,0.26262626262626299,0.30303030303030321,0.34343434343434343,0.38383838383838409,0.42424242424242431,0.46464646464646497,0.50505050505050519,0.54545454545454586,0.58585858585858608,0.6262626262626263,0.66666666666666696,0.70707070707070718,0.74747474747474785,0.78787878787878807,0.82828282828282873,0.86868686868686895,0.90909090909090917,0.94949494949494984,0.98989898989899006,1.0303030303030307,1.0707070707070709,1.1111111111111112,1.1515151515151518,1.191919191919192,1.2323232323232327,1.2727272727272729,1.3131313131313136,1.3535353535353538,1.393939393939394,1.4343434343434347,1.4747474747474749,1.5151515151515156,1.5555555555555558,1.5959595959595965,1.6363636363636367,1.6767676767676769,1.7171717171717176,1.7575757575757578,1.7979797979797985,1.8383838383838387,1.8787878787878789,1.9191919191919196,1.9595959595959598,2],"y":[-4,-3.9191919191919191,-3.8383838383838382,-3.7575757575757578,-3.6767676767676769,-3.595959595959596,-3.5151515151515151,-3.4343434343434343,-3.3535353535353534,-3.2727272727272725,-3.191919191919192,-3.1111111111111112,-3.0303030303030303,-2.9494949494949494,-2.8686868686868685,-2.7878787878787881,-2.7070707070707067,-2.6262626262626263,-2.5454545454545454,-2.4646464646464645,-2.3838383838383836,-2.3030303030303028,-2.2222222222222223,-2.141414141414141,-2.0606060606060606,-1.9797979797979797,-1.8989898989898988,-1.8181818181818179,-1.737373737373737,-1.6565656565656566,-1.5757575757575757,-1.4949494949494948,-1.4141414141414139,-1.333333333333333,-1.2525252525252522,-1.1717171717171713,-1.0909090909090908,-1.0101010101010099,-0.92929292929292906,-0.84848484848484818,-0.76767676767676729,-0.68686868686868641,-0.60606060606060597,-0.52525252525252508,-0.4444444444444442,-0.36363636363636331,-0.28282828282828243,-0.20202020202020154,-0.1212121212121211,-0.04040404040404022,0.040404040404040664,0.12121212121212199,0.20202020202020243,0.28282828282828287,0.3636363636363642,0.44444444444444464,0.52525252525252597,0.60606060606060641,0.68686868686868685,0.76767676767676818,0.84848484848484862,0.92929292929292995,1.0101010101010104,1.0909090909090917,1.1717171717171722,1.2525252525252526,1.3333333333333339,1.4141414141414144,1.4949494949494957,1.5757575757575761,1.6565656565656575,1.7373737373737379,1.8181818181818183,1.8989898989898997,1.9797979797979801,2.0606060606060614,2.1414141414141419,2.2222222222222223,2.3030303030303036,2.3838383838383841,2.4646464646464654,2.5454545454545459,2.6262626262626272,2.7070707070707076,2.7878787878787881,2.8686868686868694,2.9494949494949498,3.0303030303030312,3.1111111111111116,3.1919191919191929,3.2727272727272734,3.3535353535353538,3.4343434343434351,3.5151515151515156,3.5959595959595969,3.6767676767676774,3.7575757575757578,3.8383838383838391,3.9191919191919196,4],"type":"scatter","mode":"lines","line":{"color":"#DC2626","width":3,"dash":"dash"},"name":"f'(x) = 2x (Lineal)","showlegend":true,"marker":{"color":"rgba(255,127,14,1)","line":{"color":"rgba(255,127,14,1)"}},"error_y":{"color":"rgba(255,127,14,1)"},"error_x":{"color":"rgba(255,127,14,1)"},"xaxis":"x","yaxis":"y","frame":null}],"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ23_23"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ23_23",
  text: "<strong>Pregunta 23.</strong> Utilizando la Figura 4 de emparejamiento de funciones y derivadas, determine qué comportamiento de la derivada <span class=\"math inline\">\\(f'\\)</span> corresponde a cada función <span class=\"math inline\">\\(f\\)</span> original:",
  answers: [{"text":"Una línea recta con pendiente positiva <span class=\"math inline\">\\(f(x)\\)</span> tiene derivada constante positiva; una parábola <span class=\"math inline\">\\(f(x)\\)</span> tiene derivada lineal de pendiente positiva; una curva raíz <span class=\"math inline\">\\(f(x) = \\sqrt{x}\\)</span> tiene derivada decreciente positiva; y una función valor absoluto <span class=\"math inline\">\\(f(x) = |x|\\)</span> tiene derivada constante a trozos discontinua.","correct":true,"originalIndex":0},{"text":"La parábola tiene derivada parabólica y la raíz tiene derivada constante.","correct":false,"originalIndex":1},{"text":"El valor absoluto tiene una derivada continua lineal.","correct":false,"originalIndex":2},{"text":"Todas las funciones tienen derivadas estrictamente crecientes.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha comprendido la correspondencia entre la pendiente visual y el valor numérico de la función derivada.",
  incorrectMsg: "Incorrecto. La pendiente de f representa el valor de f'. Una función lineal tiene pendiente fija (derivada constante), una cuadrática tiene pendiente continuamente creciente (derivada lineal), una raíz se aplana (derivada decreciente) y el valor absoluto tiene pendiente constante -1 a la izquierda y 1 a la derecha.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ24_24"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ24_24",
  text: "<strong>Pregunta 24.</strong> Suponga que se conoce la gráfica de la derivada <span class=\"math inline\">\\(g'\\)</span> de una función <span class=\"math inline\">\\(g\\)</span>, la cual es una parábola cóncava hacia arriba con vértice en <span class=\"math inline\">\\((0, -2)\\)</span> y que cruza el eje horizontal en <span class=\"math inline\">\\(x = \\pm \\sqrt{2}\\)</span>. ¿Qué podemos afirmar conceptualmente sobre la función original <span class=\"math inline\">\\(g\\)</span>?",
  answers: [{"text":"<span class=\"math inline\">\\(g'(0) = -2\\)</span>; la función <span class=\"math inline\">\\(g\\)</span> es estrictamente decreciente en el intervalo <span class=\"math inline\">\\([-\\sqrt{2}, \\sqrt{2}]\\)</span> porque <span class=\"math inline\">\\(g'(x) < 0\\)</span> allí; y la diferencia <span class=\"math inline\">\\(g(6) - g(4)\\)</span> es estrictamente positiva porque la derivada <span class=\"math inline\">\\(g'(x)\\)</span> es positiva en todo el intervalo <span class=\"math inline\">\\([4, 6]\\)</span>, haciendo a <span class=\"math inline\">\\(g\\)</span> creciente en esa sección.","correct":true,"originalIndex":0},{"text":"La función <span class=\"math inline\">\\(g\\)</span> es decreciente en todo su dominio ya que <span class=\"math inline\">\\(g'(0) < 0\\)</span>.","correct":false,"originalIndex":1},{"text":"La diferencia <span class=\"math inline\">\\(g(6) - g(4)\\)</span> es negativa porque la derivada decrece a partir de <span class=\"math inline\">\\(x=0\\)</span>.","correct":false,"originalIndex":2},{"text":"Podemos calcular con total precisión el valor de la función original en un punto <span class=\"math inline\">\\(g(2)\\)</span> únicamente conociendo la gráfica de la derivada <span class=\"math inline\">\\(g'\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha aplicado de manera brillante los teoremas de crecimiento y decrecimiento a partir de la derivada.",
  incorrectMsg: "Incorrecto. Cuando g'(x) < 0, la función g decrece (por ende decrece en [-sqrt(2), sqrt(2)]). Para x > sqrt(2), g'(x) > 0, por lo que la función g es estrictamente creciente. Así, g(6) es mayor que g(4), y su diferencia g(6) - g(4) es positiva.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría G: Continuidad vs. Derivabilidad y Análisis de Puntos Singulares

Estudiaremos las razones por las cuales una función continua puede no ser derivable en ciertos puntos (esquinas, cúspides, tangentes verticales o discontinuidades).


```{=html}
<div class="plotly html-widget html-fill-item" id="htmlwidget-31dc7a6be6d92627801d" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-31dc7a6be6d92627801d">{"x":{"visdat":{"343131b9febb":["function () ","plotlyVisDat"]},"cur_data":"343131b9febb","attrs":{"343131b9febb":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":{},"y":{},"type":"scatter","mode":"lines","line":{"color":"#7C3AED","width":4},"name":"f(x) = (x+4)<sup>2/3<\/sup>","showlegend":true,"inherit":true},"343131b9febb.1":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":-4,"y":0,"type":"scatter","mode":"markers+text","marker":{"color":"#EF4444","size":10,"symbol":"triangle-down"},"text":"Cúspide (-4, 0)","textposition":"top center","name":"Cúspide","showlegend":true,"inherit":true},"343131b9febb.2":{"alpha_stroke":1,"sizes":[10,100],"spans":[1,20],"x":-4,"y":0,"xend":-4,"yend":2.5,"type":"scatter","mode":"lines","line":{"color":"#EF4444","width":1.5,"dash":"dash"},"name":"Tangente Vertical","showlegend":false,"inherit":true}},"layout":{"margin":{"b":40,"l":40,"t":50,"r":40},"title":{"text":"<b>Figura 5. Función con Cúspide (Cusp) y Tangente Vertical<\/b>","font":{"family":"Outfit, sans-serif","size":15,"color":"#1E293B"}},"xaxis":{"domain":[0,1],"automargin":true,"title":"x","range":[-8.1999999999999993,0.20000000000000001],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"yaxis":{"domain":[0,1],"automargin":true,"title":"y","range":[-0.20000000000000001,3],"gridcolor":"#F1F5F9","zerolinecolor":"#CBD5E1"},"plot_bgcolor":"#F8FAFC","paper_bgcolor":"#F8FAFC","hovermode":"closest","showlegend":true},"source":"A","config":{"modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"data":[{"x":[-8,-7.9732441471571907,-7.9464882943143813,-7.919732441471572,-7.8929765886287626,-7.8662207357859533,-7.8394648829431439,-7.8127090301003346,-7.7859531772575252,-7.7591973244147159,-7.7324414715719065,-7.7056856187290972,-7.6789297658862878,-7.6521739130434785,-7.6254180602006691,-7.5986622073578598,-7.5719063545150505,-7.5451505016722411,-7.5183946488294318,-7.4916387959866224,-7.4648829431438131,-7.4381270903010037,-7.4113712374581944,-7.384615384615385,-7.3578595317725757,-7.3311036789297663,-7.304347826086957,-7.2775919732441476,-7.2508361204013383,-7.2240802675585281,-7.1973244147157187,-7.1705685618729094,-7.1438127090301,-7.1170568561872907,-7.0903010033444813,-7.063545150501672,-7.0367892976588626,-7.0100334448160533,-6.9832775919732439,-6.9565217391304346,-6.9297658862876252,-6.9030100334448159,-6.8762541806020065,-6.8494983277591972,-6.8227424749163879,-6.7959866220735785,-6.7692307692307692,-6.7424749163879598,-6.7157190635451505,-6.6889632107023411,-6.6622073578595318,-6.6354515050167224,-6.6086956521739131,-6.5819397993311037,-6.5551839464882944,-6.528428093645485,-6.5016722408026757,-6.4749163879598663,-6.448160535117057,-6.4214046822742477,-6.3946488294314383,-6.367892976588629,-6.3411371237458196,-6.3143812709030103,-6.2876254180602009,-6.2608695652173916,-6.2341137123745822,-6.2073578595317729,-6.1806020066889635,-6.1538461538461542,-6.1270903010033448,-6.1003344481605346,-6.0735785953177253,-6.0468227424749159,-6.0200668896321066,-5.9933110367892972,-5.9665551839464879,-5.9397993311036785,-5.9130434782608692,-5.8862876254180598,-5.8595317725752505,-5.8327759197324411,-5.8060200668896318,-5.7792642140468224,-5.7525083612040131,-5.7257525083612038,-5.6989966555183944,-5.6722408026755851,-5.6454849498327757,-5.6187290969899664,-5.591973244147157,-5.5652173913043477,-5.5384615384615383,-5.511705685618729,-5.4849498327759196,-5.4581939799331103,-5.4314381270903009,-5.4046822742474916,-5.3779264214046822,-5.3511705685618729,-5.3244147157190636,-5.2976588628762542,-5.2709030100334449,-5.2441471571906355,-5.2173913043478262,-5.1906354515050168,-5.1638795986622075,-5.1371237458193981,-5.1103678929765888,-5.0836120401337794,-5.0568561872909701,-5.0301003344481607,-5.0033444816053514,-4.976588628762542,-4.9498327759197327,-4.9230769230769234,-4.896321070234114,-4.8695652173913047,-4.8428093645484953,-4.816053511705686,-4.7892976588628766,-4.7625418060200673,-4.7357859531772579,-4.7090301003344486,-4.6822742474916392,-4.6555183946488299,-4.6287625418060205,-4.6020066889632112,-4.5752508361204018,-4.5484949832775925,-4.5217391304347831,-4.4949832775919738,-4.4682274247491645,-4.4414715719063551,-4.4147157190635458,-4.3879598662207364,-4.3612040133779271,-4.3344481605351177,-4.3076923076923084,-4.280936454849499,-4.2541806020066897,-4.2274247491638794,-4.2006688963210701,-4.1739130434782608,-4.1471571906354514,-4.1204013377926421,-4.0936454849498327,-4.0668896321070234,-4.040133779264214,-4.0133779264214047,-3.9866220735785953,-3.959866220735786,-3.9331103678929766,-3.9063545150501673,-3.8795986622073579,-3.8528428093645486,-3.8260869565217392,-3.7993311036789299,-3.7725752508361206,-3.7458193979933112,-3.7190635451505019,-3.6923076923076925,-3.6655518394648832,-3.6387959866220738,-3.6120401337792645,-3.5852842809364551,-3.5585284280936458,-3.5317725752508364,-3.5050167224080271,-3.4782608695652177,-3.4515050167224084,-3.424749163879599,-3.3979933110367897,-3.3712374581939804,-3.344481605351171,-3.3177257525083617,-3.2909698996655523,-3.264214046822743,-3.2374581939799336,-3.2107023411371243,-3.183946488294314,-3.1571906354515047,-3.1304347826086953,-3.103678929765886,-3.0769230769230766,-3.0501672240802673,-3.023411371237458,-2.9966555183946486,-2.9698996655518393,-2.9431438127090299,-2.9163879598662206,-2.8896321070234112,-2.8628762541806019,-2.8361204013377925,-2.8093645484949832,-2.7826086956521738,-2.7558528428093645,-2.7290969899665551,-2.7023411371237458,-2.6755852842809364,-2.6488294314381271,-2.6220735785953178,-2.5953177257525084,-2.5685618729096991,-2.5418060200668897,-2.5150501672240804,-2.488294314381271,-2.4615384615384617,-2.4347826086956523,-2.408026755852843,-2.3812709030100336,-2.3545150501672243,-2.3277591973244149,-2.3010033444816056,-2.2742474916387962,-2.2474916387959869,-2.2207357859531776,-2.1939799331103682,-2.1672240802675589,-2.1404682274247495,-2.1137123745819402,-2.0869565217391308,-2.0602006688963215,-2.0334448160535121,-2.0066889632107028,-1.9799331103678934,-1.9531772575250841,-1.9264214046822747,-1.8996655518394654,-1.872909698996656,-1.8461538461538467,-1.8193979933110365,-1.7926421404682271,-1.7658862876254178,-1.7391304347826084,-1.7123745819397991,-1.6856187290969897,-1.6588628762541804,-1.632107023411371,-1.6053511705685617,-1.5785953177257523,-1.551839464882943,-1.5250836120401337,-1.4983277591973243,-1.471571906354515,-1.4448160535117056,-1.4180602006688963,-1.3913043478260869,-1.3645484949832776,-1.3377926421404682,-1.3110367892976589,-1.2842809364548495,-1.2575250836120402,-1.2307692307692308,-1.2040133779264215,-1.1772575250836121,-1.1505016722408028,-1.1237458193979935,-1.0969899665551841,-1.0702341137123748,-1.0434782608695654,-1.0167224080267561,-0.98996655518394672,-0.96321070234113737,-0.93645484949832802,-0.90969899665551868,-0.88294314381270933,-0.85618729096989998,-0.82943143812709064,-0.80267558528428129,-0.77591973244147194,-0.7491638795986626,-0.72240802675585325,-0.6956521739130439,-0.66889632107023456,-0.64214046822742521,-0.61538461538461586,-0.58862876254180652,-0.56187290969899717,-0.53511705685618782,-0.50836120401337848,-0.48160535117056913,-0.45484949832775889,-0.42809364548494955,-0.4013377926421402,-0.37458193979933085,-0.34782608695652151,-0.32107023411371216,-0.29431438127090281,-0.26755852842809347,-0.24080267558528412,-0.21404682274247477,-0.18729096989966543,-0.16053511705685608,-0.13377926421404673,-0.10702341137123739,-0.08026755852842804,-0.053511705685618693,-0.026755852842809347,0],"y":[2.5198420997897464,2.5085927812952162,2.4973181832207549,2.4860180767884832,2.4746922295725042,2.4633404054152326,2.4519623643412078,2.4405578624683057,2.4291266519162424,2.4176684807122784,2.4061830926940049,2.3946702274091112,2.3831296200120087,2.3715610011571973,2.3599640968892364,2.3483386285291976,2.3366843125574528,2.325000860492652,2.3132879787667395,2.301545368595844,2.2897727258468783,2.2779697408996675,2.2661360985044219,2.2542714776343602,2.242375551333275,2.2304479865578322,2.2184884440143677,2.2064965779899555,2.194472036177487,2.182414459494507,2.1703234818955219,2.1581987301774928,2.146039823778207,2.1338463745672018,2.1216179866288982,2.1093542560375891,2.0970547706238958,2.0847191097322981,2.0723468439693056,2.0599375349418301,2.0474907349852831,2.0350059868808907,2.0224828235617069,2.0099207678067526,1.9973193319226901,1.9846780174124028,1.9719963146298076,1.9592737024201903,1.9465096477453103,1.9337036052924739,1.9208550170667194,1.9079633119652133,1.895027905332888,1.8820481984982957,1.8690235782885807,1.855953416522405,1.8428370694795775,1.8296738773460575,1.8164631636329094,1.8032042345676853,1.7898963784566131,1.7765388650158385,1.7631309446698609,1.7496718478151536,1.7361607840468194,1.7225969413459714,1.7089794852253541,1.6953075578305326,1.6815802769937698,1.6677967352374916,1.6539559987239898,1.6400571061477494,1.6260990675664944,1.6120808631667221,1.5980014419591506,1.5838597203991176,1.5696545809265412,1.5553848704195952,1.5410493985557356,1.5266469360731478,1.5121762129250633,1.4976359163187063,1.483024688629859,1.4683411251831961,1.4535837718875919,1.4387511227145584,1.4238416170068104,1.408853636602643,1.3937855027603661,1.3786354728654004,1.3634017369008204,1.3480824136600755,1.3326755466783118,1.3171790998561101,1.3015909527465128,1.2859088954728768,1.2701306232413039,1.2542537304070933,1.2382757040497561,1.2221939170055112,1.2060056202997642,1.1897079349146757,1.1732978428184271,1.15677217717296,1.1401276116255918,1.1233606485766827,1.1064676063001206,1.0894446047753699,1.0722875500686859,1.0549921170762016,1.0375537304121614,1.0199675431906661,1.0022284134076835,0.98433087758030824,0.96626912124040865,0.94803694580754461,0.92962773127831921,0.91103439406230224,0.89224933916333526,0.87326440574293329,0.85407080490116827,0.83465904825869974,0.8150188656066627,0.7951391094890119,0.77500764406766742,0.75461121495745354,0.7339352958542068,0.71296390664389797,0.69167939617145824,0.67006218081894486,0.64809042728007316,0.62573966410489001,0.60298230124536534,0.5797870292218853,0.55611805849042273,0.53193414324847244,0.50718730917695209,0.48182116619570303,0.45576862590882694,0.42894874200513039,0.40126221790143402,0.37258481388051645,0.34275729600061738,0.31156938008834306,0.27873253125502395,0.24383022624194289,0.20621704628026713,0.16478052095887322,0.11722134634180012,0.056354145464105707,0.056354145464105707,0.11722134634180012,0.16478052095887322,0.20621704628026713,0.24383022624194289,0.27873253125502395,0.31156938008834306,0.34275729600061738,0.37258481388051645,0.40126221790143307,0.4289487420051295,0.45576862590882605,0.48182116619570214,0.50718730917695132,0.53193414324847166,0.55611805849042195,0.57978702922188452,0.60298230124536456,0.62573966410488924,0.64809042728007238,0.67006218081894409,0.69167939617145757,0.7129639066438973,0.73393529585420614,0.75461121495745287,0.77500764406766676,0.79513910948901123,0.81501886560666204,0.83465904825869908,0.8540708049011676,0.87326440574293329,0.89224933916333526,0.91103439406230224,0.92962773127831921,0.94803694580754461,0.96626912124040865,0.98433087758030824,1.0022284134076835,1.0199675431906661,1.0375537304121614,1.0549921170762016,1.0722875500686859,1.0894446047753699,1.1064676063001206,1.1233606485766827,1.1401276116255918,1.15677217717296,1.1732978428184271,1.1897079349146757,1.2060056202997642,1.2221939170055112,1.2382757040497561,1.2542537304070933,1.2701306232413039,1.2859088954728768,1.3015909527465128,1.3171790998561101,1.3326755466783118,1.3480824136600755,1.3634017369008204,1.3786354728654004,1.3937855027603661,1.408853636602643,1.4238416170068104,1.4387511227145584,1.4535837718875919,1.4683411251831961,1.483024688629859,1.4976359163187063,1.5121762129250633,1.5266469360731478,1.5410493985557356,1.5553848704195952,1.5696545809265412,1.5838597203991176,1.5980014419591506,1.6120808631667221,1.6260990675664944,1.6400571061477494,1.6539559987239894,1.6677967352374912,1.6815802769937698,1.6953075578305326,1.7089794852253541,1.7225969413459714,1.7361607840468194,1.7496718478151536,1.7631309446698609,1.7765388650158385,1.7898963784566131,1.8032042345676853,1.8164631636329094,1.8296738773460575,1.8428370694795775,1.855953416522405,1.8690235782885807,1.8820481984982957,1.895027905332888,1.9079633119652133,1.9208550170667194,1.9337036052924739,1.9465096477453103,1.9592737024201903,1.9719963146298076,1.9846780174124028,1.9973193319226901,2.0099207678067526,2.0224828235617069,2.0350059868808907,2.0474907349852831,2.0599375349418301,2.0723468439693056,2.0847191097322981,2.0970547706238958,2.1093542560375891,2.1216179866288982,2.1338463745672018,2.146039823778207,2.1581987301774928,2.1703234818955219,2.182414459494507,2.1944720361774865,2.206496577989955,2.2184884440143673,2.2304479865578317,2.2423755513332746,2.2542714776343598,2.2661360985044214,2.2779697408996671,2.2897727258468779,2.3015453685958436,2.3132879787667391,2.325000860492652,2.3366843125574528,2.3483386285291976,2.3599640968892364,2.3715610011571973,2.3831296200120087,2.3946702274091112,2.4061830926940049,2.4176684807122784,2.4291266519162424,2.4405578624683057,2.4519623643412078,2.4633404054152326,2.4746922295725042,2.4860180767884832,2.4973181832207549,2.5085927812952162,2.5198420997897464],"type":"scatter","mode":"lines","line":{"color":"#7C3AED","width":4},"name":"f(x) = (x+4)<sup>2/3<\/sup>","showlegend":true,"marker":{"color":"rgba(31,119,180,1)","line":{"color":"rgba(31,119,180,1)"}},"error_y":{"color":"rgba(31,119,180,1)"},"error_x":{"color":"rgba(31,119,180,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[-4],"y":[0],"type":"scatter","mode":"markers+text","marker":{"color":"#EF4444","size":10,"symbol":"triangle-down","line":{"color":"rgba(255,127,14,1)"}},"text":"Cúspide (-4, 0)","textposition":"top center","name":"Cúspide","showlegend":true,"error_y":{"color":"rgba(255,127,14,1)"},"error_x":{"color":"rgba(255,127,14,1)"},"line":{"color":"rgba(255,127,14,1)"},"xaxis":"x","yaxis":"y","frame":null},{"x":[-4,-4],"y":[0,2.5],"type":"scatter","mode":"lines","line":{"color":"#EF4444","width":1.5,"dash":"dash"},"name":"Tangente Vertical","showlegend":false,"marker":{"color":"rgba(44,160,44,1)","line":{"color":"rgba(44,160,44,1)"}},"error_y":{"color":"rgba(44,160,44,1)"},"error_x":{"color":"rgba(44,160,44,1)"},"xaxis":"x","yaxis":"y","frame":null}],"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ25_25"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ25_25",
  text: "<strong>Pregunta 25.</strong> Describa los valores de <span class=\"math inline\">\\(x\\)</span> en los cuales la función racional <span class=\"math inline\">\\(f(x) = \\dfrac{2}{x-3}\\)</span> es derivable, justificando el resultado geométricamente:",
  answers: [{"text":"Es derivable para todo <span class=\"math inline\">\\(x \\neq 3\\)</span>. En <span class=\"math inline\">\\(x=3\\)</span>, la función posee una discontinuidad infinita (asíntota vertical), por lo que al no ser continua, es imposible que sea derivable en dicho punto de acuerdo al Teorema 2.1.","correct":true,"originalIndex":0},{"text":"Es derivable en todo número real ya que el límite del cociente de diferencias siempre existe.","correct":false,"originalIndex":1},{"text":"Es derivable únicamente en el intervalo <span class=\"math inline\">\\((-\\infty, 3)\\)</span> debido a restricciones del numerador.","correct":false,"originalIndex":2},{"text":"No es derivable en <span class=\"math inline\">\\(x=3\\)</span> pero sí es continua allí porque tiene límite infinito.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La discontinuidad infinita en x = 3 impide la derivabilidad.",
  incorrectMsg: "Incorrecto. En x = 3 la función tiene una asíntota vertical y no está definida, por lo tanto no es continua. Por el teorema 'derivabilidad implica continuidad', si no es continua, no puede ser derivable.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ26_26"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ26_26",
  text: "<strong>Pregunta 26.</strong> Analice el gráfico interactivo de la Figura 5. Describa por qué la función irracional <span class=\"math inline\">\\(f(x) = (x+4)^{2/3}\\)</span> no es derivable exactamente en el punto <span class=\"math inline\">\\(x = -4\\)</span>:",
  answers: [{"text":"La función es continua en <span class=\"math inline\">\\(x=-4\\)</span>, pero presenta una cúspide (cusp) donde las pendientes por la izquierda tienden a <span class=\"math inline\">\\(-\\infty\\)</span> y por la derecha a <span class=\"math inline\">\\(+\\infty\\)</span>, provocando una tangente vertical con pendiente indefinida.","correct":true,"originalIndex":0},{"text":"No es derivable porque la función tiene una discontinuidad infinita en <span class=\"math inline\">\\(x=-4\\)</span>.","correct":false,"originalIndex":1},{"text":"Es derivable porque las derivadas laterales existen y son ambas iguales a cero.","correct":false,"originalIndex":2},{"text":"No es continua en <span class=\"math inline\">\\(x=-4\\)</span>, de manera que infringe el Teorema 2.1.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! La presencia de una cúspide (esquina vertical) anula la derivabilidad.",
  incorrectMsg: "Incorrecto. f(x) = (x+4)^(2/3) es continua en x = -4 puesto que f(-4) = 0. No obstante, su derivada f'(x) = 2 / [3*(x+4)^(1/3)] tiende a -infinito cuando x se acerca por la izquierda y a +infinito por la derecha. Esto genera una cúspide vertical.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ27_27"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ27_27",
  text: "<strong>Pregunta 27.</strong> Determine el dominio de derivabilidad de la siguiente función definida por partes: <span class=\"math inline\">\\(f(x) = \\begin{cases} x^2 - 4, & x \\le 0 \\\\ 4 - x^2, & x > 0 \\end{cases}\\)</span>:",
  answers: [{"text":"Es derivable para todo <span class=\"math inline\">\\(x \\neq 0\\)</span>. En <span class=\"math inline\">\\(x=0\\)</span>, la función presenta una discontinuidad de salto de magnitud <span class=\"math inline\">\\(8\\)</span> (ya que <span class=\"math inline\">\\(\\lim_{x \\to 0^-} f(x) = -4\\)</span> y <span class=\"math inline\">\\(\\lim_{x \\to 0^+} f(x) = 4\\)</span>), por lo que no es derivable allí.","correct":true,"originalIndex":0},{"text":"Es derivable en todo número real ya que las expresiones a izquierda y derecha son polinomios derivables.","correct":false,"originalIndex":1},{"text":"Es derivable en <span class=\"math inline\">\\(x=0\\)</span> porque la derivada de ambas ramas da <span class=\"math inline\">\\(2x\\)</span> y <span class=\"math inline\">\\(-2x\\)</span>, que evaluados en <span class=\"math inline\">\\(0\\)</span> resultan en <span class=\"math inline\">\\(0\\)</span>.","correct":false,"originalIndex":2},{"text":"Es continua pero no derivable en <span class=\"math inline\">\\(x=0\\)</span> porque las derivadas laterales difieren en signo.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Al ser discontinua en x=0, no puede ser derivable allí, a pesar de que los límites de las pendientes tiendan a cero.",
  incorrectMsg: "Incorrecto. Aunque las derivadas de cada rama tienden a 0 en x=0, la función en sí es discontinua en x=0 (salto de -4 a 4). Al no ser continua, la función no puede ser derivable en x=0.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

---

### Categoría H: Derivadas Laterales, Teoremas y Límites Especiales

Para concluir, abordaremos el cálculo riguroso de límites laterales de derivadas, el teorema de derivabilidad implica continuidad y el comportamiento de funciones oscilatorias.


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ28_28"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ28_28",
  text: "<strong>Pregunta 28.</strong> Determine si la siguiente función por partes es continua y derivable en el punto de cambio de comportamiento <span class=\"math inline\">\\(x = 2\\)</span>: <span class=\"math inline\">\\(f(x) = \\begin{cases} x^2 + 1, & x \\le 2 \\\\ 4x - 3, & x > 2 \\end{cases}\\)</span>:",
  answers: [{"text":"Es continua en <span class=\"math inline\">\\(x=2\\)</span> (<span class=\"math inline\">\\(f(2) = 5\\)</span>) y sí es derivable en <span class=\"math inline\">\\(x=2\\)</span> ya que las derivadas laterales existen y coinciden perfectamente: <span class=\"math inline\">\\(f'_{-}(2) = 4\\)</span> y <span class=\"math inline\">\\(f'_{+}(2) = 4\\)</span>.","correct":true,"originalIndex":0},{"text":"Es continua pero no derivable en <span class=\"math inline\">\\(x=2\\)</span> porque hay un pico o esquina brusca.","correct":false,"originalIndex":1},{"text":"No es continua en <span class=\"math inline\">\\(x=2\\)</span> y por ende no es derivable allí.","correct":false,"originalIndex":2},{"text":"Las derivadas laterales no coinciden en valor ya que <span class=\"math inline\">\\(2^2 + 1 \\neq 4(2) - 3\\)</span>.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Cumple con la continuidad y la igualdad de derivadas laterales, haciendo que sea derivable.",
  incorrectMsg: "Incorrecto. Primero, continuidad: lim_{x->2-} f(x) = 2^2+1 = 5 y lim_{x->2+} f(x) = 4(2)-3 = 5, por lo que es continua. Segundo, derivadas laterales: f'-(2) = d/dx(x^2+1)|_{x=2} = 2x|_{x=2} = 4; f'+(2) = d/dx(4x-3)|_{x=2} = 4. Coinciden, por lo que es derivable.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ29_29"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ29_29",
  text: "<strong>Pregunta 29.</strong> Evaluando los teoremas y propiedades fundamentales de la derivabilidad en un punto <span class=\"math inline\">\\(x=c\\)</span>, determine cuál de las siguientes proposiciones lógicas es la única VERDADERA:",
  answers: [{"text":"La derivabilidad implica de forma estricta continuidad (si <span class=\"math inline\">\\(f\\)</span> es derivable en <span class=\"math inline\">\\(c\\)</span>, entonces es continua en <span class=\"math inline\">\\(c\\)</span>), pero la continuidad no garantiza derivabilidad (como en la función <span class=\"math inline\">\\(f(x)=|x|\\)</span> en <span class=\"math inline\">\\(x=0\\)</span>).","correct":true,"originalIndex":0},{"text":"La continuidad en un punto es condición suficiente para la existencia de la derivada en dicho punto.","correct":false,"originalIndex":1},{"text":"Si existen las derivadas por izquierda y por derecha en un punto, la función es derivable en él sin importar sus valores de continuidad.","correct":false,"originalIndex":2},{"text":"Una función con tangente vertical en un punto es derivable en dicho punto.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha identificado el Teorema fundamental 2.1 y la naturaleza asimétrica de la relación.",
  incorrectMsg: "Incorrecto. La derivabilidad es una condición más fuerte que la continuidad. Toda función derivable es continua (Teorema 2.1), pero el recíproco es falso: la función valor absoluto es continua en 0 pero no es derivable por poseer una esquina.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```


```{=html}
<div class="quiz-placeholder" data-qid="quiz_DerivQ30_30"></div>
<script>
window.quizRegistry = window.quizRegistry || [];
window.quizRegistry.push({
  qid: "quiz_DerivQ30_30",
  text: "<strong>Pregunta 30.</strong> Estudie el comportamiento en el origen de las funciones oscilatorias especiales <span class=\"math inline\">\\(f(x) = \\begin{cases} x \\sin(1/x), & x \\neq 0 \\\\ 0, & x = 0 \\end{cases}\\)</span> y <span class=\"math inline\">\\(g(x) = \\begin{cases} x^2 \\sin(1/x), & x \\neq 0 \\\\ 0, & x = 0 \\end{cases}\\)</span>. ¿Cuál de las afirmaciones describe de manera correcta su derivabilidad en <span class=\"math inline\">\\(x = 0\\)</span>?",
  answers: [{"text":"<span class=\"math inline\">\\(f(x)\\)</span> es continua pero no derivable en <span class=\"math inline\">\\(x=0\\)</span> porque su cociente de diferencias <span class=\"math inline\">\\(\\sin(1/x)\\)</span> oscila sin límite entre <span class=\"math inline\">\\(-1\\)</span> y <span class=\"math inline\">\\(1\\)</span> cuando <span class=\"math inline\">\\(x \\to 0\\)</span>; mientras que <span class=\"math inline\">\\(g(x)\\)</span> sí es derivable en <span class=\"math inline\">\\(x=0\\)</span> con <span class=\"math inline\">\\(g'(0) = 0\\)</span> debido a que su cociente de diferencias es <span class=\"math inline\">\\(x\\sin(1/x)\\)</span> que colapsa a <span class=\"math inline\">\\(0\\)</span> por el Teorema del Sándwich.","correct":true,"originalIndex":0},{"text":"Ambas funciones son derivables en <span class=\"math inline\">\\(x=0\\)</span> con derivada igual a cero debido a la amortiguación sinusoidal.","correct":false,"originalIndex":1},{"text":"<span class=\"math inline\">\\(f(x)\\)</span> no es continua en el origen, por lo que automáticamente no es derivable allí.","correct":false,"originalIndex":2},{"text":"<span class=\"math inline\">\\(g(x)\\)</span> es discontinua y no derivable en <span class=\"math inline\">\\(x=0\\)</span> debido a las oscilaciones infinitas de alta frecuencia.","correct":false,"originalIndex":3}],
  allowRetry: true,
  correctMsg: "¡Correcto! Ha resuelto analíticamente la gran disyuntiva de las oscilaciones infinitas amortiguadas de primer y segundo orden.",
  incorrectMsg: "Incorrecto. Para f(x), el cociente de diferencias es [x<em>sin(1/x) - 0]/x = sin(1/x), cuyo límite no existe por oscilación. Para g(x), el cociente es [x^2</em>sin(1/x) - 0]/x = x<em>sin(1/x). Dado que -|x| <= x</em>sin(1/x) <= |x|, por el teorema del sándwich el límite es 0. Así, g'(0) = 0.",
  submitButton: "Enviar Respuesta",
  inputType: "radio",
  randomOrder: true,
  isRank: false
});
</script>
```

