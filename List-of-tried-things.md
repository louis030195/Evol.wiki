# Herbivorous agent

* [Sparse](#sparse)

* [Dense](#dense)

***
***
***
***
***
***
***
***

## Sparse
### Observations
```
var rayDistance = 5f;
float[] rayAngles = { 0f, 45f, 90f, 135f, 180f, 110f, 70f };
var detectableObjects = new[] { "food" };
AddVectorObs(rayPer.Perceive(rayDistance, rayAngles, detectableObjects, 0f, 0f));
AddVectorObs(gameObject.transform.rotation.z);
AddVectorObs(gameObject.transform.rotation.x);
```
### Actions
```
transform.Rotate(new Vector3(0, Mathf.Clamp(vectorAction[1], -1f, 1f), 0), Time.fixedDeltaTime * 500);
transform.Translate(new Vector3(0, 0, 0.1f) * Mathf.Clamp(vectorAction[0], 0f, 2f));
```
### Rewards
Die : -10, 0.01 every actions (reward for staying alive)
### Agents and context
10 herbivorous

20 herbs
### Result
Max convergence at ~100k steps, ~9.5 reward max

Agent is slow to reach herbs but succeed

***

## Dense
### Observations
```
var rayDistance = 5f;
float[] rayAngles = { 0f, 45f, 90f, 135f, 180f, 110f, 70f };
var detectableObjects = new[] { "food" };
AddVectorObs(rayPer.Perceive(rayDistance, rayAngles, detectableObjects, 0f, 0f));
AddVectorObs(gameObject.transform.rotation.z);
AddVectorObs(gameObject.transform.rotation.x);
```
### Actions
```
transform.Rotate(new Vector3(0, Mathf.Clamp(vectorAction[1], -1f, 1f), 0), Time.fixedDeltaTime * 500);
transform.Translate(new Vector3(0, 0, 0.1f) * Mathf.Clamp(vectorAction[0], 0f, 2f));
```

### Rewards
Hit herb 50, -0.01 every actions (reward for eating)
### Agents and context
10 herbivorous

20 herbs
### Result
Max convergence at ~100k steps, ~47 reward max

Agent is fast to reach herbs


