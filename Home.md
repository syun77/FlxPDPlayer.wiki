# Cocos2d-x / Particle Designerの技術的な資料

* [[ cocos2d-x ] -パーティクル・システムを使用する①-](http://arit-clt.com/2014/05/07/cocos2d-x-パーティクル・システムを使用する①/)
* [ParticleDesignerの使い方について](http://d.hatena.ne.jp/corrupt/20111204/1322927748)
* [Particle Designer v2 スタートアップガイド](http://wonderpla.net/blog/engineer/how-to-particle-designer-2/)
* [cocos2dのパーティクルの設定まとめ](http://nomadarian.com/archives/356)
* [Particle2dx](http://particle2dx.com)
 * ParticleDesignerの機能をHTML5に移植したもの
* [[CCParticleSystemの実装コード]]

# FlxEmitter / FlxParticleに関する資料

* [Flixel - FlxEmitter.start()の詳細](http://www40.atwiki.jp/spellbound/pages/1554.html)


## 個人的なまとめ

* FlxEmitterExtを使うと、パーティクルの初期速度(distance)と初期角度(angle)を設定できる
 * angleはラジアンであることに注意
* Particle Designerはエミッタの動きは記述できない
* FlxEmitter.makeParticles([テクスチャファイル], [パーティクルの最大数]) でエミッタの保持するパーティクルを生成できる
* FlxEmitter.start()のFrequencyは、パーティクルの発射間隔秒。小さいほどたくさん発射される
 * Particle2dxにおけるEmissionRateは、1秒当たりのパーティクル発射数
 * よって、Frequency = 1 / EmissionRate
* Particle Designer上のY軸のプラスは上。HaxeFlixelはプラスが下
 * そのため角度は上下逆となる(角度にマイナスを掛ければ上下反転できる)
* 速度の単位は1秒当たりの移動ピクセル数。これはHaxeFlixelと同じ
* 乱数の扱いは、Particle Designer上は、「基準値(base)±変動値(var)」
 * HaxeFlixelは、min〜maxの範囲指定の乱数となる
 * そのため、以下の変換処理が必要となる
 * min = base - var
 * max = base + var