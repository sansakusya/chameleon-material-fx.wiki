# ray-mmd マテリアル

## ray-mmd ファイル・マテリアルフォルダ一覧

| ファイル名 | 説明 | 
| :--- | :--- | 
| HSVtoRGB.hlsl| コントローラー(.pmx)で操作したHSVの値を、ray-mmdのRGB形式に変換するプログラム。各マテリアルFXから読み込まれて実行される。 | 
| LICENSE.txt | ray-mmdの利用規約。 | 
| material_common_mono.fxsub | カメレオンマテリアル用のプログラム。各マテリアルFXから読み込まれて実行される。 | 
| material_crystal_mono.fxsub | Crystalマテリアル専用のプログラム。 | 
| ray_chameleon_controller_HSV.pmx | 各マテリアルの色を制御するコントローラー。 | 
| readme.txt | 利用規約。 | 

| フォルダ名 | 説明 | 
| :--- | :--- | 
| _NormalMap | プリセットマテリアルで使用される各種マップが有ります。 | 
| ClearCort | プラスチックや車の塗装の様な透明な層を表現するマテリアル。 | 
| Cloth | 布表現のマテリアル。 | 
| Crystal | 透過ガラスのマテリアル。 | 
| Emissive | 発光体表現のマテリアル。 | 
| Eye | 瞳向けのマテリアル。 | 
| Hair | 髪の毛向けのマテリアル。 | 
| Metal | 金属向けのマテリアル。 | 
| Mouth | 口・舌向けのマテリアル。 | 
| Skin | 肌向けのマテリアル。 | 

## コントローラーの説明
モーフの命名規則：`[マテリアル名]`+`[識別番号]`+`[制御軸]`
- マテリアル名：`skin`, `hair`, `eye`, `mouth`, `cloth`, `emissive`, `clear`, `metal`, `crystal`
- 識別番号：`01` ~ `05`
- 制御軸：`H`(色相) / `S`(彩度) / `V`(明度)

例) skin01H, hair02S, eye03V

`skin01_*.fx` を割り当てた材質は、コントローラーの `skin01H/skin01S/skin01V` で色が変わります。

| 制御軸 | 説明 | 
| :--- | :--- | 
| H | (Hue / 色相) 色相を調整します。スライダーを動かすことで、色が「赤→黄→緑→青→紫→赤」に変化します。 |
| S | (Saturation / 彩度) 色の鮮やかさを調整します。[0.0：モノクロ ~ 1.0：ビビット] |
| V | (Value / 明度) 色の明るさを調整します。 [0.0：真っ暗 ~ 1.0：非常に明るい] | 

## ClearCoatフォルダ
プラスチックや車の塗装の様な透明な層を表現するマテリアル。
| clearcort[識別番号]_color.fx | clearcortNT[識別番号]_color.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |


## Clothフォルダ
布表現のマテリアル。
| cloth[識別番号]_color_normal.fx | cloth[識別番号]_color_rough.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| cloth[識別番号]_color_silk.fx | cloth[識別番号]_color_swim.fx |
| ![](image.png) | ![](image.png) |
| clothNT[識別番号]_color_normal.fx | clothNT[識別番号]_color_rough.fx |
| ![](image.png) | ![](image.png) |
| clothNT[識別番号]_color_silk.fx | clothNT[識別番号]_color_swim.fx |
| ![](image.png) | ![](image.png) |

## Crystalフォルダ
透過ガラスのマテリアル。
| crystal[識別番号]_color_clear.fx | crystal[識別番号]_color_rough.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| crystal[識別番号]_color_slime.fx | crystal[識別番号]_color_slime+.fx |
| ![](image.png) | ![](image.png) |

## Emissiveフォルダ
発光体表現のマテリアル。
| emissive[識別番号]_color.fx | emissiveNT[識別番号]_color.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Eyeフォルダ
瞳向けのマテリアル。
| eye[識別番号]_color.fx | eyeNT[識別番号]_color.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Hairフォルダ
髪の毛向けのマテリアル。
| hair[識別番号]_color_matte.fx | hair[識別番号]_color_normal.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| hair[識別番号]_color_smooth.fx | hairNT[識別番号]_color_matte.fx |
| ![](image.png) | ![](image.png) |
| hairNT[識別番号]_color_normal.fx | hairNT[識別番号]_color_smooth.fx |
| ![](image.png) | ![](image.png) |

## Metalフォルダ
金属向けのマテリアル。
| metal[識別番号]_color_matte.fx | metal[識別番号]_color_normal.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| metal[識別番号]_color_smooth.fx | metalNT[識別番号]_color_matte.fx |
| ![](image.png) | ![](image.png) |
| metalNT[識別番号]_color_normal.fx | metalNT[識別番号]_color_smooth.fx |
| ![](image.png) | ![](image.png) |

## Mouthフォルダ
口・舌向けのマテリアル。
| mouth[識別番号]_color.fx | mouthNT[識別番号]_color.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Skinフォルダ
肌向けのマテリアル。
| skin[識別番号]_color.fx | skin[識別番号]_color_wet.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| skin[識別番号]_color_wet+.fx | skinNT[識別番号]_color.fx |
| ![](image.png) | ![](image.png) |
| skinNT[識別番号]_color_wet.fx | skinNT[識別番号]_color_wet+.fx |
| ![](image.png) | ![](image.png) |