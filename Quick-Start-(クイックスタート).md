## Quick Start (クイックスタート)

### 1.ファイルの配置
解凍した`Chameleon_HSV`フォルダ, `Chameleon_RGB`フォルダを以下に配置してください。

#### 【Ray-MMDの場合】
- お使いの`ray-mmd\Materials`フォルダ内へ配置してください。
#### 【sdPBRの場合】
- お使いの`sdPBR\material`フォルダ内へ配置してください。

### 2. MMEでの割り当て
MMD右上の「MMEffect」パネルを開き、以下の手順で割り当ててください。

#### 【Ray-MMDの場合】
1. `MaterialMap` タブを選択します。
2. 適用したいモデルの材質に対し、`XXX_cham.fx` を割り当てます。

#### 【sdPBRの場合】
1. `Main` タブを選択します。
2. 適用したいモデルの材質に対し、`sdPBR_XXX_cham.fx` を割り当てます。

### 3. コントローラーの使用

色味を調整するには、使用しているエフェクトと同じフォルダにある`.pmx`ファイルを読み込んでください。

| 対象シェーダー | 参照するフォルダ | 読み込むコントローラー (.pmx) |
| :--- | :--- | :--- |
| Ray-MMD | Chameleon_HSV | `ray_chameleon_controller_HSV.pmx` |
| Ray-MMD | Chameleon_RGB | `ray_chameleon_controller_RGB.pmx` |
| sdPBR | Chameleon_HSV | `sdPBRChameleonControllerHSV.pmx` |
| sdPBR | Chameleon_RGB | `sdPBRChameleonControllerRGB.pmx` |

#### 【使い方】
MMDの「表情操作（モーフ）」パネルから、以下の調整が可能です。
| 対象コントローラー | モーフ名 | 説明 |
| :--- | :--- | :--- |
| HSV版コントローラー | `H (Hue) `| 色相（色の種類）を調整します。 |
|  | `S (Saturation)` | 鮮やかさを調整します。|
|  | `V (Value)` | 明るさを調整します。 |
|  |  |  |
| RGB版コントローラー | `R+ (Red)` | 赤の成分の強さを調整します。 |
|  | `G+ (Green)` | 緑の成分の強さを調整します。 |
|  | `B+ (Blue)` | 青の成分の強さを調整します。 |
|  | `V- (Value)` | 全体の明るさを一括で調整します。 |