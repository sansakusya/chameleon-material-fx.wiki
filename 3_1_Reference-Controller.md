# コントローラー操作解説 (Reference-Controller)

## コントローラーの共通仕様
モーフの命名規則：`[マテリアル名]`+`[識別番号]`+`[制御軸]`
- マテリアル名：`skin`, `hair`, `eye`, `mouth`, `cloth`, `emissive`, `clear`, `metal`, `crystal`
- 識別番号：`01` ~ `05`
- 制御軸：
  * HSV版： `H`(色相) / `S`(彩度) / `V`(明度)
  * RGB版： `R+`(赤成分) /`G+`(緑成分) /`B+`(青成分) /`V-`(明度成分) 

例）
- HSV版：skin01H, hair02S, eye03V
- RGB版：skin01R+, hair02G+, eye03B+, Mouth04V-

---
## 1. HSV版 (Chameleon_HSV)
直感的に「色そのもの」や「鮮やかさ」を変えたい場合に適しています。

| 制御軸 | 説明 | Description |
| :--- | :--- | :--- |
| **H (Hue)** | **色相**：色の種類を調整します。「赤→黄→緑→青→紫→赤」に変化します。 | Adjusts the color tone (Hue). |
| **S (Saturation)** | **彩度**：色の鮮やかさを調整します。[0.0:モノクロ ～ 1.0:ビビット] | Adjusts the color intensity (Saturation). |
| **V (Value)** | **明度**：色の明るさを調整します。[0.0:真っ暗 ～ 1.0:非常に明るい] | Adjusts the brightness (Value). |

---

## 2. RGB版 (Chameleon_RGB)
特定の色の成分（赤み、青みなど）を細かく調整したい場合に適しています。

| 制御軸 | 説明 | Description |
| :--- | :--- | :--- |
| **R+ (Red)** | **赤成分**：赤の強さを個別に調整します。 | Increases the intensity of the red component. |
| **G+ (Green)** | **緑成分**：緑の強さを個別に調整します。 | Increases the intensity of the green component. |
| **B+ (Blue)** | **青成分**：青の強さを個別に調整します。 | Increases the intensity of the blue component. |
| **V- (Value)** | **明度成分**：全体の明るさを一括で下げます。 | Adjusts the overall brightness (Value) collectively. |

---

## モーフ対応（例）
`skin01_*.fx` を割り当てた材質を操作する場合：

* **HSV版を使用時**： コントローラーの `skin01H` / `skin01S` / `skin01V` で操作
* **RGB版を使用時**： コントローラーの `skin01R+` / `skin01G+` / `skin01B+` / `skin01V-` で操作

---

## 関連リファレンス
* 実際の割り当て手順については 
  
  [使い方の基本(ray-mmd)](2_1_Basic-Usage-ray-mmd) 

  [使い方の基本(sdPBR)](2_2_Basic-Usage-sdPBR) 
  
  を参照してください。
* 各フォルダ内のファイル構成については [ファイル・材質構成一覧 (Reference-Files)](3_2_Reference-Files) を参照してください。