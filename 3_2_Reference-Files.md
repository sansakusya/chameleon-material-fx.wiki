# ファイル・材質構成一覧 (Reference-File)

## 1. ray-mmd
Chameleon_Material_FX_for_ray-mmd.zip
| フォルダ名 | 説明 | 
| :--- | :--- | 
| Chameleon_HSV | カメレオンマテリアルFXのHSV版です。 | 
| Chameleon_RGB | カメレオンマテリアルFXのRGB版です。 | 

## 2. sdPBR
Chameleon_Material_FX_for_sdPBR.zip
| フォルダ名 | 説明 | 
| :--- | :--- | 
| Chameleon_HSV | カメレオンマテリアルFXのHSV版です。 | 
| Chameleon_RGB | カメレオンマテリアルFXのRGB版です。 | 

# ray-mmd マテリアル

## ray-mmd ファイル・マテリアルフォルダ一覧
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

| ファイル名 | 説明 | 
| :--- | :--- |  
| material_common_mono.fxsub | カメレオンマテリアル用のプログラム。各マテリアルFXから読み込まれて実行される。 | 
| material_crystal_mono.fxsub | Crystalマテリアル専用のプログラム。 | 
| ray_chameleon_controller_HSV.pmx | 各マテリアルの色を制御するコントローラー。 |  
|  |  |
| HSVtoRGB.hlsl| [※HSVのみ]コントローラー(.pmx)で操作したHSVの値を、ray-mmdのRGB形式に変換するプログラム。各マテリアルFXから読み込まれて実行される。 | 

識別番号：01 ~ 05
## ClearCoat
プラスチックや車の塗装の様な透明な層を表現するマテリアル。
| clearcort[識別番号]_cham.fx | clearcortNT[識別番号]_cham.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |


## Cloth
布表現のマテリアル。
| cloth[識別番号]_cham_normal.fx | cloth[識別番号]_cham_rough.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| cloth[識別番号]_cham_silk.fx | cloth[識別番号]_cham_swim.fx |
| ![](image.png) | ![](image.png) |
| clothNT[識別番号]_cham_normal.fx | clothNT[識別番号]_cham_rough.fx |
| ![](image.png) | ![](image.png) |
| clothNT[識別番号]_cham_silk.fx | clothNT[識別番号]_cham_swim.fx |
| ![](image.png) | ![](image.png) |

## Crystal
透過ガラスのマテリアル。
| crystal[識別番号]_cham_clear.fx | crystal[識別番号]_cham_rough.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| crystal[識別番号]_cham_slime.fx | crystal[識別番号]_cham_slime+.fx |
| ![](image.png) | ![](image.png) |

## Emissive
発光体表現のマテリアル。
| emissive[識別番号]_cham.fx | emissiveNT[識別番号]_cham.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Eye
瞳向けのマテリアル。
| eye[識別番号]_cham.fx | eyeNT[識別番号]_cham.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Hair
髪の毛向けのマテリアル。
| hair[識別番号]_cham_matte.fx | hair[識別番号]_cham_normal.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| hair[識別番号]_cham_smooth.fx | hairNT[識別番号]_cham_matte.fx |
| ![](image.png) | ![](image.png) |
| hairNT[識別番号]_cham_normal.fx | hairNT[識別番号]_cham_smooth.fx |
| ![](image.png) | ![](image.png) |

## Metal
金属向けのマテリアル。
| metal[識別番号]_cham_matte.fx | metal[識別番号]_cham_normal.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| metal[識別番号]_cham_smooth.fx | metalNT[識別番号]_cham_matte.fx |
| ![](image.png) | ![](image.png) |
| metalNT[識別番号]_cham_normal.fx | metalNT[識別番号]_cham_smooth.fx |
| ![](image.png) | ![](image.png) |

## Mouth
口・舌向けのマテリアル。
| mouth[識別番号]_cham.fx | mouthNT[識別番号]_cham.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |

## Skin
肌向けのマテリアル。
| skin[識別番号]_cham.fx | skin[識別番号]_cham_wet.fx |
| :--- | :--- | 
| ![](image.png) | ![](image.png) |
| skin[識別番号]_cham_wet+.fx | skinNT[識別番号]_cham.fx |
| ![](image.png) | ![](image.png) |
| skinNT[識別番号]_cham_wet.fx | skinNT[識別番号]_cham_wet+.fx |
| ![](image.png) | ![](image.png) |