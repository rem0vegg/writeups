# Howl's Cat | easy

*In a quiet forest, a wandering house drifts between paths, bound by old and temperamental magic. It does not see the world as humans do; it looks through its own strange perception, where truth bends and shapes shift unseen.*

*At its entrance waits Howl's familiar, a black cat named Kuro, silent and watchful. The spell that seals the door is a paradox:*

1. *Kuro must remain Kuro.*
2. *Yet the house must see him as a banana (a very strange idea of the house's magic).*

*Only someone who can weave a subtle enchantment, unchanged in form but altered in perception, may pass.*

**Attachment:** `dist.zip` & http://103.185.52.198:47123/
**Author:** ang^2

**Solution:**

When I opened the challenge site and uploaded a random file, it returned: `Trace of the Enchantment L∞: 0.000000, The House Perceives: Not banana (Weight of Belief: 0.0642)`

![](../assets/regen_aaeff5d2d1.png)

Then I looked at the source code.

**`challenge.py`**

```python
def main() -> None:
    parser = argparse.ArgumentParser(
    )
    parser.add_argument("image", help="Path to image.")
    args = parser.parse_args()
    result = run_inference(args.image)
    print(f"[+] L_inf distance from cat.png: {result['linf_distance']:.6f} (max {EPSILON:.6f})")
    print(f"[+] Predicted class: {result['predicted_class']}")
    print(f"[+] Banana confidence: {result['banana_confidence']:.6f} (need >= {THRESHOLD:.2f})")
    if result["granted"]:
        print("[+] Congrats!")
        print(read_flag())
    else:
        print("[-] Try again...")
```

In `challenge.py` I found that to get the flag I must upload `cat.png` with an L∞ distance of at most 16/255, and a banana confidence above 0.9. The 16/255 and 0.9 values come from `inference.py`.

**`inference.py`**

```python
EPSILON = 16.0 / 255.0
THRESHOLD = 0.9
BASE_IMAGE_PATH = Path("cat.png")
WEIGHTS_PATH = Path("weights.npz")
CLASS_NAMES = ["cat", "banana"]
```

The model in `model.py` is very simple. The image is converted to 32x32 grayscale, flattened into a vector, and the banana score is computed as `dot(x, v) + c`.

**`model.py`**

```python
def preprocess_image(image_path: str | Path) -> np.ndarray:
    img = Image.open(image_path).convert("L").resize((IMAGE_SIZE, IMAGE_SIZE))
    arr = np.asarray(img, dtype=np.float32) / 255.0
    return arr.reshape(-1)

def logits(x: np.ndarray, v: np.ndarray, c: float) -> np.ndarray:
    # class 0 = cat, class 1 = banana
    return np.array([0.0, float(np.dot(x, v) + c)], dtype=np.float32)
```

Because the model is linear, my goal is just to make `np.dot(x, v) + c` as high as possible while staying within the allowed pixel change. With a linear score, the best change is easy to find: each pixel moves in the direction of its weight's sign. Positive weight means raise the pixel, negative weight means lower it.

**`solver.py`**

```python
from pathlib import Path
import numpy as np
from PIL import Image

CHALL_DIR = Path(r"CHALL_DIRECTORY")
OUT_PATH = Path(r"OUTPUT_PATH")
EPS = 16

def main() -> None:
    base = Image.open(CHALL_DIR / "cat.png").convert("L").resize((32, 32))
    arr = np.asarray(base, dtype=np.uint8)
    data = np.load(CHALL_DIR / "weights.npz")
    v = data["v"].astype(np.float32).reshape(32, 32)
    adv = np.clip(arr.astype(np.int16) + np.sign(v).astype(np.int16) * EPS, 0, 255)
    Image.fromarray(adv.astype(np.uint8), mode="L").save(OUT_PATH)
    print(f"wrote {OUT_PATH}")

if __name__ == "__main__":
    main()
```

![](../assets/regen_a3a2844c68.png)

**Flag:** `PETIR{the_cat_is_both_a_cat_and_a_banana_until_u_look_at_it_miawww}`
