# Util
p5 のオブジェクトをmainでnewしているがrandomを他のtsでもやりたいが色んな所（敵１体、１体）にp５の変数持たせるのは気持ち悪いので
Util　classを作って共有したいが方法がわからなかったので試行錯誤した

import p5 from "p5";

export class Util {
    static p = null;

    static setP5(p5) { Util.p = p5; }
    static isP5():boolean { return (Util.p != null); }

    static getRandInt(size:number=10000) :number {
        let ret = 0;
        if( Util.isP5() ) {
            ret = Util.p.round(Util.p.random(size));
        }
        return ret;
    }

    static rand = null;
    static rrr(func):number {
        return func(100);
    }

    static rr():number {
        return Util.rand(1000);
    }

    static r4 = null;
}

な感じの実装にして使い方

### 1
        Util.setP5(p); // pのポインタを渡す
        Util.getRandInt(1000);

### 2
        Util.rand = p.random; // 関数ポインタを渡す
        Util.rand(100); 

### 3
        // 組み合わせもいける
        Util.r4 = () => {
            return p.round(p.random(100));
        };
        console.log(Util.r4()); 
