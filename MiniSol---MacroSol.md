# Compositional Verification of Smart Contracts

[source paper, https://arxiv.org/pdf/2107.08583.pdf - S. Wesley et al. ](https://arxiv.org/pdf/2107.08583.pdf)

## The formal grammar of the MacroSol language.
<pre>
hFNamei ::= a valid function name
hVNamei ::= a valid variable name
hCNamei ::= a valid contract name
hLiterali ::= an integer, Boolean, or address literal
hTypesi ::= uint | bool | address | mapping( address => uint ) | hCNamei
hOperatori ::= == | != | < | > | + | - | * | / | && | || | !
hExpri ::= hLiterali | hVNamei | this | msg.sender | hExpri hOperatori hExpri
| address( hVNamei ) | hExpri.hFNamei ( hExpri, . . . )
| hFNamei ( hExpri, . . . ) | hExpri [ hExpri ] . . . [ hExpri ]
hAssigni ::= hVNamei = hExpri | hExpri = new hCNamei( hExpri, . . . )
| hExpri [ hExpri ] . . . [ hExpri ] = hExpri
hDecli ::= hTypesi hVNamei
hStmti ::= hDecli | hAssigni | require( hExpri ) | assert( hExpri ) | return
| if( hExpri ) { hStmti } | while( hExpri ) { hStmti } | hStmti; hStmti
hCtori ::= constructor ( hDecli, . . . ) public { hStmti }
hFunci ::= function hFNamei ( hDecli, . . . ) public { hStmti }
hContracti ::= contract hCNamei { hDecli; . . . ; hCtori hFunci . . . }
hBundlei ::= hContracti hContracti . . .
</pre>

## The formal grammar of the MiniSol language.
<pre>
hFNamei ::= a valid function name
hVNamei ::= a valid variable name
hCNamei ::= a valid contract name
hLiterali ::= an integer, Boolean, or address literal
hSimpleTypei ::= mapping( address => hSimpleTypei ) | int | uint | bool
hComplexTypei ::= hSimpleTypei | address | hCNamei
hGlobali ::= block.number | block.timestamp | tx.origin | msg.sender | msg.value
hOperatori ::= == | != | < | > | + | - | * | / | && | || | !
hExpri ::= hLiterali | hVNamei | hGlobali | hExpri hOperatori hExpri
| this | hExpri.hFNamei.value( hExpri ) ( hExpri, . . . )
| hFNamei ( hExpri, . . . ) | address( hVNamei )
| hExpri.balance | hExpri [ hExpri ] . . . [ hExpri ]
hDecli ::= hComplexTypei hVNamei
hAssigni ::= hVNamei = hExpri | hExpri = new hCNamei( hExpri, . . . )
| hExpri [ hExpri ] . . . [ hExpri ] = hExpri
hStmti ::= hDecli | hAssigni | require( hExpri ) | assert( hExpri ) | return
| return hExpri | if( hExpri ) { hStmti } | while( hExpri ) { hStmti }
| hStmti; hStmti | hExpri.transfer( hExpri )
hPayablei ::= payable | 
hVisi ::= public | internal
hRetVali ::= returns ( hSimpleTypei ) | 
hCtori ::= constructor ( hDecli, . . . ) public hPayablei { hStmti }
hFunci ::= function hFNamei ( hDecli, . . . ) hVisi hPayablei hRetVali { hStmti }
hContracti ::= contract hCNamei { hDecli; . . . ; hCtori hFunci . . . }
hBundlei ::= hContracti hContracti . . .