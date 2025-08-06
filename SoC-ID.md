## RZ/G2 Series
| SoC | CONFIG | compatible | pfc | Device Tree | Misc|
|---|---|---|---|---|---|
|RZ/G2M(v3.0)|CONFIG_ARCH_R8A774A3|.compatible = "renesas,r8a774a3"|pfc-r8a7796.c|r8a774a3.dtsi||
<pre>
RZ/G2M(v3.0)	CONFIG_ARCH_R8A774A3	.compatible = "renesas,r8a774a3"	pfc-r8a7796.c		r8a774a3.dtsi
RZ/G2N		CONFIG_ARCH_R8A774B1	.compatible = "renesas,r8a774b1"	pfc-r8a77965.c		r8a774b1.dtsi
RZ/G2E		CONFIG_ARCH_R8A774C0	.compatible = "renesas,r8a774c0"	pfc-r8a77990.c
RZ/G2H		CONFIG_ARCH_R8A774E1	.compatible = "renesas,r8a774e1"	pfc-r8a7795.c

RZ/G2L				pfc-r9a07g044l.c
  Kernel: r9a07g044l2-smarc.dts + r9a07g044l2.dtsi + rzg2l-smarc.dtsi
  u-boot: arch/arm/dts/smarc-rzg2l.dts + r9a07g044l.dtsi + r9a07g044l-u-boot.dtsi

RZ/G2LC  pfc-r9a07g044c.c
  Kernel: r9a07g044l2-smarc.dts + r9a07g044l2.dtsi + rzg2l-smarc.dtsi
  u-boot: arch/arm/dts/smarc-rzg2lc.dts + r9a07g044c.dtsi + r9a07g044c-u-boot.dtsi

RZ/G2UL				
</pre>

## RZ/G3 Series
<pre>
RZ/G3S

RZ/G3E

RZ/G3L
</pre>

## RZ/V2 Series
<pre>
RZ/V2H


RZ/V2N


RZ/V2L  pfc-r9a07g044l.c (use G2L)
  Kernel: r9a07g054l2-smarc.dts + r9a07g054l2.dtsi + r9a07g054l.dtsi + rzg2l-smarc.dtsi
  u-boot: 

RZ/V2M

RZ/V2MA
</pre>

## older
<pre>
---- RZ/A Series ----
RZ/A1H			CONFIG_ARCH_R7S72100	.compatible = "renesas,r7s72100"
RZ/A2M			CONFIG_ARCH_R7S9210	.compatible = "renesas,r7s9210"

---- RZ/G1 Series ----
RZ/G1H			CONFIG_ARCH_R8A7742	.compatible = "renesas,r8a7742"
RZ/G1M			CONFIG_ARCH_R8A7743	.compatible = "renesas,r8a7743" 	pfc-r8a7791.c
RZ/G1N			CONFIG_ARCH_R8A7744	.compatible = "renesas,r8a7744"
RZ/G1E			CONFIG_ARCH_R8A7745	.compatible = "renesas,r8a7745"		pfc-r8a7794.c
RZ/G1C			CONFIG_ARCH_R8A77470	.compatible = "renesas,r8a77470"	pfc-r8a77470.c

---- R-Car Gen 1 Series ----
R-Car M1A		CONFIG_ARCH_R8A7778		.compatible = "renesas,r8a7778"
R-Car H1		CONFIG_ARCH_R8A7779		.compatible = "renesas,r8a7779"
R-Car H2		CONFIG_ARCH_R8A7790		.compatible = "renesas,r8a7790"
R-Car M2W		CONFIG_ARCH_R8A7791		.compatible = "renesas,r8a7791"
R-Car V2H		CONFIG_ARCH_R8A7792		.compatible = "renesas,r8a7792"

---- R-Car Gen 2 Series ----
R-Car M2N		CONFIG_ARCH_R8A7793		.compatible = "renesas,r8a7793"
R-Car E2		CONFIG_ARCH_R8A7794		.compatible = "renesas,r8a7794"
R-Car H3		CONFIG_ARCH_R8A77950	.compatible = "renesas,r8a7795"
R-Car H3		CONFIG_ARCH_R8A77951	.compatible = "renesas,r8a7795"

---- R-Car Gen 3 Series ----
R-Car H3 (v1)	CONFIG_ARCH_R8A77950
R-Car H3 (v2+)	CONFIG_ARCH_R8A77951
R-Car H3-N
R-Car M3-W		CONFIG_ARCH_R8A77960	.compatible = "renesas,r8a7796"
R-Car M3-W+		CONFIG_ARCH_R8A77961	.compatible = "renesas,r8a77961"
R-Car M3-N		CONFIG_ARCH_R8A77965	.compatible = "renesas,r8a77965"
R-Car V3M		CONFIG_ARCH_R8A77970	.compatible = "renesas,r8a77970"
R-Car V3H		CONFIG_ARCH_R8A77980	.compatible = "renesas,r8a77980"
R-Car E3		CONFIG_ARCH_R8A77990	.compatible = "renesas,r8a77990"
R-Car D3		CONFIG_ARCH_R8A77995	.compatible = "renesas,r8a77995"

---- R-Mobile Series ----
R-Mobile APE6	CONFIG_ARCH_R8A73A4		.compatible = "renesas,r8a73a4"
R-Mobile A1		CONFIG_ARCH_R8A7740		.compatible = "renesas,r8a7740"

---- SH-Mobile Series ----
SH-Mobile AG5	CONFIG_ARCH_SH73A0		.compatible = "renesas,sh73a0"

</pre>






















