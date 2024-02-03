Welcome to the PD777 wiki!

# 命令メモ

## 「A2-A1=>A1, N=>L」について

A2レジスタからA1レジスタを引いて、結果をA1レジスタに格納する命令だが間違っている？

バトルベーダーの弾除けの当たり判定部分で、X軸でスプライトを検索しているが、その部分がおかしい。
A1レジスタではなくA2レジスタで判定するようになるようにすると、正常に弾除けに当たるようになる。
（単純にA1レジスタにA2レジスタを代入するように変更して対処した。詳しい変更内容は、void PD777::execSubA2andA1toA1()を参照）

    //
    // 弾除けとの当たり判定
    // 当たってない +1に返る
    //
    Entry22E: ; caller 535
        // HとA1の入れ替え
    22E C54      JS 54                            ; Move K[10:1] to A[10:1], 0 to A11, Jump to A[11:1], Push next A[11:1] up to ROM address stack
    25C 300      N<0> => L                          ; N => L[2:1]
    238 0DA BOJ  M-K<A>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    270 A43      JP 43                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
    261 A44      JP 44                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
        // Y座標が0x5A以上のとき 弾除け
    Label243: ; from 270
    243 0E2 BOJ  M-K<2>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    206 A44      JP 44                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
        // Y座標が0x5A以上、0x61以下のとき
        // X座標の判定
    20D 301      N<1> => L                          ; N => L[2:1]
    21B 698      K<8> => A2                       ; Store K[7:1] to A2[7:1]
    237 09E BOJ  M-K<E>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    26E 6A4      K<4> => A2                       ; Store K[7:1] to A2[7:1]
    25D 0AA BOJ  M-K<A>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    23A 6B0      K<0> => A2                       ; Store K[7:1] to A2[7:1]
    274 0B6 BOJ  M-K<6>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    269 6BC      K<C> => A2                       ; Store K[7:1] to A2[7:1]
    253 0C2 BOJ  M-K<2>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    226 A44      JP 44                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
    24C 2BD BOJ/ M-A2, N<1> => L                    ; Skip if (M[H[5:1],L[2:1]][7:1]-A2[7:1]) makes non borrow, N => L[2:1]
    218 A44      JP 44                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
    231 34D BOJ  A2-A1 => A1, N<1> => L             ; Subtract A2[7:1] and A1[7:1], store to A1[7:1], Skip if borrow, N => L[2:1]
    262 5B9      K<9> => L<1>,H<9>              ; Store K[7:6] to L[2:1] and K[5:1] to H[5:1]
        // 弾除けにヒットした
    Label245: ; from 256
        // 衝突判定 X座標と同じものを見つける 
        // A1:X座標   見つかったら +1に返る
        // @todo ここA1ではなく、A2じゃないんだろうか？？
    245 D12      JS 12                            ; Move K[10:1] to A[10:1], 0 to A11, Jump to A[11:1], Push next A[11:1] up to ROM address stack
    20A A44      JP 44                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
        // 弾除け見つかった
    215 302      N<2> => L                          ; N => L[2:1]
    22B 0C9 BOJ  M-K<9>                           ; Skip if (M[H[5:1],L[2:1]][7:1]-K[7:1]) makes borrow
    256 A45      JP 45                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
        // パターン[0,0x49) 弾除けのパターン
    22C 3CE      H => A1, N<2> => L                 ; Move H[5:1] to A1[5:1], 0 => A1[7:6], N => L[2:1]
    258 599      K<9> => L<0>,H<9>              ; Store K[7:6] to L[2:1] and K[5:1] to H[5:1]
    230 380      A1 => M, N<0> => L                 ; Move A1[7:1] to M[H[5:1],L[2:1]][7:1], N => L[2:1]

## 「H+K=>H」について

「H+K=>H ; H[5:1]+K[5:1]=>H[5:1], Skip if carry」

バトルベーダーで、キャリー発生時にスキップをすると、得点をスプライトに反映する部分で挙動がおかしくなる。

5bit計算でのキャリーの取り扱いが違うのかもしれない？
単純にスキップしないようにして対処している。詳しくはvoid PD777::execAddHKtoH()を参照。

    得点をスプライトに反映させるときに、キャリーによるスキップを行うと変な挙動を取る。
    初回の「21F 4C1 CAJ  H+K<$01> => H」でスキップをするとA1が不定になる。
    // @param A2: 数字のパターン番号
    Entry207: ; caller 3F3
    207 59F      K<$1F> => L<0>,H<$1F>              ; Store K[7:6] to L[2:1] and K[5:1] to H[5:1]
    Label20F: ; from 201
    20F 300      N<0> => L                          ; N => L[2:1]
    21F 4C1 CAJ  H+K<$01> => H                      ; H[5:1]+K[5:1] => H[5:1], Skip if carry
    23F 605      K<$05> => A1                       ; Store K[7:1] to A1[7:1]
    27E 28A EQJ  M=A1, N<2> => L                    ; Skip if (M[H[5:1],L[2:1]][7:1]-A1[7:1]) makes zero, N => L[2:1]
    27D A0F      JP $20F                            ; Move K[10:1] to A[10:1], Jump to A[11:1]
    27B 392      A2 => M, N<2> => L                 ; Move A2[7:1] to M[H[5:1],L[2:1]][7:1], N => L[2:1]
    277 058      MA => A                            ; Move M[H[5:1]][28:1] to (A4[7:1],A3[7:1],A2[7:1],A1[7:1])

## 「H=A1, N=>L」について

「H=A1, N=>L ; Skip if (H[5:1]-A1[5:1]) makes zero, N=>L[2:1]」命令で5ビットで判定すると挙動がおかしくなるので7bitで判定している。

void PD777::execTestEquHA1_EQJ()を参照。
