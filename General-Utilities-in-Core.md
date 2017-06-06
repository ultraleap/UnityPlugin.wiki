## Pardon our dust! This page is still under construction.

# Garbageless LINQ queries using `Query()`

`using Leap.Unity.Query`

```csharp
private List<GameObject> _gameObjectCollection = new List<GameObject>();

private GameObject SecondObjectNamedFoo() {
  return _gameObjectCollection.Query()
                              .Where(o => o.name.Equals("Foo"))
                              .Skip(1)
                              .FirstOrDefault();
}
```

# Simple animation using `Tween`

`using Leap.Unity.Animation`

```csharp
private void OneShotTweenUp() {
  Tween.Single()
       .Target(this.transform)
       .ToLocalPosition(this.transform.localPosition + Vector3.up * upwardSpeed)
       .OverTime(1F)
       .OnReachEnd(() => { Debug.Log("I'm done tweening!"); });
}
```

# Generic (Non-MonoBehaviour) Pooling with `Pool`

Pool anything that can be constructed with a `new` keyword. This can save you having to hold a lot of private buffer list variables in your MonoBehaviours, for example. (Unfortunately, this does not work with any MonoBehaviours, but it _does_ work with GameObjects.)

```csharp
private void MyFunctionNeedsATemporaryList() {
  List<int> myTempList;
  try {
    myTempList = Pool<List<int>>.Spawn();
    for (int i = 0; i < 10; i++) myTempList.Add(i);
    Debug.Log("I've got a pooled list: " + myTempList);
  }
  finally {
    myTempList.Clear(); // Clear the list before returning it to the pool!
    Pool<List<Int>>.Recycle(myTempList);
  }
}
```

# Data Structures

- `RingBuffer`
- `SmoothedVector3`
- `SmoothedFloat`
- `DeltaBuffer`