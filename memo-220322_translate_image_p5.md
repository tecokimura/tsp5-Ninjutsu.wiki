# 画像の反転と回転についてメモ

## Source
```
    drawImage(index:number, x:number, y:number,
              isFlip=false, 
              r:number=0, transX=0, transY=0,
              a:number=100) {

        // 画像サイズを図る
        let imgObj= this.getImage(index);
        let imgHarfW = imgObj.width/2;
        let imgHarfH = imgObj.height/2;

        this.p.push();
  
        // まず中心位置に変更する
        this.p.translate(x+imgHarfW, y+imgHarfH);

        // 反転描画
        if( isFlip ) {
            this.p.scale(-1, 1);
        }

        // 回転描画
        if( r != 0) {
            // 回転の中心位置を調整する
            this.p.angleMode(this.p.DEGREES);
            this.p.translate(transX, transY);
            this.p.rotate(r);
            this.p.translate(transX*-1, transY*-1);
        }

        // Blend
        if( 0 < a && a < 100) {
            this.p.blendMode(this.p.SOFT_LIGHT);
        }

        // 塗りつぶし
        // this.p.tint(0, 153, 204, 127);
        
        // 画像の真ん中を中心にする
        this.p.image(imgObj, imgHarfW*-1, imgHarfH*-1);

        this.p.pop();
```

## 回転
```
// 度で回転できるようにモードを変更
this.p.angleMode(this.p.DEGREES);
// 回転したい中心位置を調整（画像の中心で回転したいか、頭を中心に回転したいなど）
this.p.translate(transX, transY);
// 角度を渡して回転させる
this.p.rotate(r);
// 回転用に移動した位置をもとに戻す
this.p.translate(transX*-1, transY*-1);
```

## 水平反転
```
// 中心位置を反転する描画の真ん中に移動してあるので
// scaleで変換して終わり(popでもとに戻している）
this.p.scale(-1, 1);
```


## 半透明
```
// よくわからなかったのでBLENDで対応
this.p.blendMode(this.p.SOFT_LIGHT);
```



