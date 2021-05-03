# Mitochondrial annotation
```
blastn from blobtools.
#######################
contig_4527__unscaffolded       9901    24421   contig_4527__unscaffolded       GU946976.1      99.656  13385   1       35      2993    16373   1       13344   0.0     Bison bison     Eukaryota       Bison bison isolate B790 mitochondrion, complete genome
#########################


echo "contig_4527__unscaffolded" |cdbyank PGA_assembly.fasta.cidx >MitoDNA.fasta


Submitted fasta sequence to MITOS2 webserver for annotation
http://mitos2.bioinf.uni-leipzig.de/overview.py?hash=ye4VphDG

```


### Mitos2 output
```
#unpolished mitochondrial contig

Warning(s) and peculiarities:

    Split/duplicated features: atp8, cox3, cox1, nad2, nad1, nad6, nad5, nad4
    Non standard features: lagli
    Internal stops in: nad2, atp8, cox1
    Translational exceptions:
    start=nad5,nad6,nad6,nad1,nad1,nad2,nad2,nad2,lagli,cox1,cox1,cox1,atp8,cox3,cox3,nad4,nad4,nad4,nad5,nad5,
    stop=nad5,nad6,nad6,nad6,nad1,nad1,nad1,nad2,nad2,nad2,nad2,lagli,cox1,cox1,cox1,atp8,atp8,cox3,cox3,nad4,nad4,nad4,nad5,nad5,nad5,
    Overlaps:(cox3,cox3):38; (nad1,nad1):17; (nad2,nad2):14; (nad6,nad6):13; (cox1,cox1):11; (atp8,atp8):11; (nad5,nad5):11; (nad1,nad1):8; (nad5,nad5):8; (cox1,cox1):5; (nad4,nad4):5; (nad5,nad5):4; (trnI,trnQ):3; (trnG,nad3):3; (nad2,nad2):2; (lagli,cox1):2; (cox3,cox3):2; (trnT,trnP):1; (OL,trnC):1; (atp6,cox3):1; (nad4,nad4):1; (nad5,nad5):1;

```
Mitochondrial gff
```
contig_4527__unscaffolded	mitos	gene	204	293	1716984.5	+	.	Name=nad5_1-b
contig_4527__unscaffolded	mitos	gene	643	675	1075.5	-	.	Name=nad6_2
contig_4527__unscaffolded	mitos	gene	714	929	10778227.9	-	.	Name=nad6_1
contig_4527__unscaffolded	mitos	gene	917	1102	12992308.9	-	.	Name=nad6_0
contig_4527__unscaffolded	mitfi	tRNA	1106	1174	6.40000002322e-14	-	.	Name=trnE(ttc)
contig_4527__unscaffolded	mitos	gene	1179	2318	1586579039.6	+	.	Name=cob
contig_4527__unscaffolded	mitfi	tRNA	2322	2391	2.39999999041e-11	+	.	Name=trnT(tgt)
contig_4527__unscaffolded	mitfi	tRNA	2391	2457	1.70000000188e-10	-	.	Name=trnP(---)
contig_4527__unscaffolded	mitos	rep_origin	2646	3162	31051877.3	+	.	Name=OH
contig_4527__unscaffolded	mitfi	tRNA	3352	3418	1.09999997392e-12	+	.	Name=trnF(gaa)
contig_4527__unscaffolded	mitfi	rRNA	3419	4377	0.0	+	.	Name=rrnS
contig_4527__unscaffolded	mitfi	tRNA	4378	4444	8.50000018288e-12	+	.	Name=trnV(tac)
contig_4527__unscaffolded	mitfi	rRNA	4445	6019	0.0	+	.	Name=rrnL
contig_4527__unscaffolded	mitfi	tRNA	6021	6095	6.99999997203e-12	+	.	Name=trnL2(taa)
contig_4527__unscaffolded	mitos	gene	6104	6823	579618971.4	+	.	Name=nad1_0-a
contig_4527__unscaffolded	mitos	gene	6807	6977	89414875.4	+	.	Name=nad1_1
contig_4527__unscaffolded	mitos	gene	6970	7050	41519662.8	+	.	Name=nad1_0-b
contig_4527__unscaffolded	mitfi	tRNA	7056	7124	1.30000001107e-13	+	.	Name=trnI(gat)
contig_4527__unscaffolded	mitfi	tRNA	7122	7193	1.69999999558e-15	-	.	Name=trnQ(ttg)
contig_4527__unscaffolded	mitfi	tRNA	7196	7264	1.70000003793e-14	+	.	Name=trnM(cat)
contig_4527__unscaffolded	mitos	gene	7265	7414	46745331.5	+	.	Name=nad2_1-a
contig_4527__unscaffolded	mitos	gene	7401	8144	220145920.4	+	.	Name=nad2_0
contig_4527__unscaffolded	mitos	gene	8143	8181	2443025.4	+	.	Name=nad2_1-b
contig_4527__unscaffolded	mitos	gene	8188	8310	518475.9	+	.	Name=nad2_1-c
contig_4527__unscaffolded	mitfi	tRNA	8312	8378	6.59999995194e-13	+	.	Name=trnW(tca)
contig_4527__unscaffolded	mitfi	tRNA	8380	8448	3.60000007235e-12	-	.	Name=trnA(tgc)
contig_4527__unscaffolded	mitfi	tRNA	8450	8524	4.50000019886e-12	-	.	Name=trnN(gtt)
contig_4527__unscaffolded	mitfi	rep_origin	8527	8558	7.60000007372e-10	+	.	Name=OL
contig_4527__unscaffolded	mitfi	tRNA	8558	8625	1.80000007954e-11	-	.	Name=trnC(gca)
contig_4527__unscaffolded	mitfi	tRNA	8626	8693	8.79999998957e-17	-	.	Name=trnY(gta)
contig_4527__unscaffolded	mitos	gene	8698	9216	117396.7	+	.	Name=lagli
contig_4527__unscaffolded	mitos	gene	9215	9493	434132060.3	+	.	Name=cox1_0-a
contig_4527__unscaffolded	mitos	gene	9489	9554	98743277.7	+	.	Name=cox1_1
contig_4527__unscaffolded	mitos	gene	9544	10242	1087300310.9	+	.	Name=cox1_0-b
contig_4527__unscaffolded	mitfi	tRNA	10243	10313	3.69999994185e-12	-	.	Name=trnS2(tga)
contig_4527__unscaffolded	mitfi	tRNA	10321	10388	1.49999998533e-10	+	.	Name=trnD(gtc)
contig_4527__unscaffolded	mitos	gene	10390	11073	540057985.2	+	.	Name=cox2
contig_4527__unscaffolded	mitfi	tRNA	11077	11143	3.70000010448e-13	+	.	Name=trnK(ttt)
contig_4527__unscaffolded	mitos	gene	11145	11225	996163.8	+	.	Name=atp8_1
contig_4527__unscaffolded	mitos	gene	11215	11340	1491514.1	+	.	Name=atp8_0
contig_4527__unscaffolded	mitos	gene	11454	11990	217108972.7	+	.	Name=atp6
contig_4527__unscaffolded	mitos	gene	11990	12313	205437227.6	+	.	Name=cox3_0-a
contig_4527__unscaffolded	mitos	gene	12312	12680	230900142.7	+	.	Name=cox3_0-b
contig_4527__unscaffolded	mitos	gene	12643	12774	35265085.9	+	.	Name=cox3_1
contig_4527__unscaffolded	mitfi	tRNA	12776	12844	7.40000020896e-13	+	.	Name=trnG(tcc)
contig_4527__unscaffolded	mitos	gene	12842	13191	77509087.6	+	.	Name=nad3
contig_4527__unscaffolded	mitfi	tRNA	13192	13260	8.5000000094e-11	+	.	Name=trnR(tcg)
contig_4527__unscaffolded	mitos	gene	13261	13557	42690855.6	+	.	Name=nad4l
contig_4527__unscaffolded	mitos	gene	13822	14223	340538478.0	+	.	Name=nad4_0-a
contig_4527__unscaffolded	mitos	gene	14223	14666	382532176.6	+	.	Name=nad4_0-b
contig_4527__unscaffolded	mitos	gene	14662	14922	210810706.0	+	.	Name=nad4_1
contig_4527__unscaffolded	mitfi	tRNA	14933	15002	7.09999975479e-11	+	.	Name=trnH(gtg)
contig_4527__unscaffolded	mitfi	tRNA	15003	15063	1.79999994998e-06	+	.	Name=trnS1(gct)
contig_4527__unscaffolded	mitfi	tRNA	15065	15135	3.9999999351e-17	+	.	Name=trnL1(tag)
contig_4527__unscaffolded	mitos	gene	15398	16036	636892529.2	+	.	Name=nad5_0-a
contig_4527__unscaffolded	mitos	gene	16029	16148	93736590.0	+	.	Name=nad5_1-a
contig_4527__unscaffolded	mitos	gene	16138	1	214806089.6	+	.	Name=nad5_0-b
```

#probably needs polished and reannotated.
