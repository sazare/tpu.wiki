tpuのコードの特徴

1. defvar, defunがどちらもdefprop
2. 関数の定義の順番は、常にforward refのみ。
3. loop関数などはない時代のlispで、go で制御している
4. プログラムの処理内容について
 4.1. (stest u res) は、uがなければ、resから同じ(unifiableな)リテラルを1つだけ残して他は消す
 4.2. (stest u res) で、uがあると、無条件にresからuとunifiableなリテラルを消す・・・


結局、testがかけた関数はなにかかけるが、かけていないものは正体不明のままか・・・

