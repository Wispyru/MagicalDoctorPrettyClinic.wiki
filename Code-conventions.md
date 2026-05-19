## Miro document

This is a document that i made myself in miro. Our miro was used so that other people in our team could easily look over everything they needed. In this Wiki i will lay it all out once more.

<img width="478.5" height="677.5" alt="Code Conventions" src="https://github.com/user-attachments/assets/61f071e9-1b63-4373-9a7c-d7ae697d02f0" />

---

## Code conventions

Code conventies zijn vastgestelde regels waar wij ons aan moeten houden wanneer wij aan het coderen zijn. Deze zijn opgedeeld in drie categorieën:

- Function conventies
- Variable conventies
- General scripting conventies

---

### Function conventions

- Pascal case (E.G. CheckForInteraction())
- Name must match the functionality the function provides
- Function must have a matching description
- Always add a summary ("///" lets you write one immediately)

**Example — correct:**
```csharp
/// <summary>
/// Checks if the given tile is part of a match of 3 or more and destroys them if so.
/// </summary>
public bool CheckForMatches(GameObject current, bool fromPlayer = false)
{
    // ...
}
```

**Example — incorrect:**
```csharp
// no summary, vague name
public bool Check(GameObject g)
{
    // ...
}
```

---

### Variable conventions

- Public variables: Pascal case (E.G. IsActive)
- Private variables: camel case with an underscore prefix (E.G. _currentIndex)
- `[SerializeField]` is NEVER a public variable
- If the variable needs to be accessed from another script, make it public. If not, make it private
- Names must match what the variable is used for

**Example — correct:**
```csharp
public bool IsAnimating;

[SerializeField]
private float _fallSpeed = 10f;

private int _matchComboCount;
```

**Example — incorrect:**
```csharp
// public SerializeField, wrong casing, vague name
[SerializeField]
public float Speed;

private int Count;
```

---

### General scripting conventions

- Enums get their own script (make sure it is not a MonoBehaviour)
- Remove `Start()` and `Update()` if they are not needed in the script
- Everything gets its own separate function for readability, so you can easily find what you made if changes need to be made
- Remove `Debug.Log` lines when you are done debugging

**Example — correct:**
```csharp
public class GridCascade : MonoBehaviour
{
    public void TriggerCascade()
    {
        StartCoroutine(CascadeRoutine());
    }

    private IEnumerator CascadeRoutine()
    {
        // separate function for each step
        List<...> fallingTiles = CompactColumns();
        FillEmptySlots(fallingTiles);
        yield return StartCoroutine(AnimateFall(fallingTiles));
        CheckCascadeMatches();
    }
}
```

**Example — incorrect:**
```csharp
public class GridCascade : MonoBehaviour
{
    void Start() { } // unused, should be removed

    void Update() { } // unused, should be removed

    public void TriggerCascade()
    {
        // everything crammed into one function
        Debug.Log("cascading"); // debug log left in
        for (int i = 0; i < grid.Length; i++) { /* ... */ }
    }
}
```