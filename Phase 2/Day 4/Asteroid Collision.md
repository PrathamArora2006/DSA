# Asteroid Collision

Given an array of asteroids, where the sign of each value is its direction (positive = right, negative = left) and its absolute value is its size, simulate collisions and return the state of the asteroids after everything settles. Two asteroids only collide if a right-moving one is immediately followed by a left-moving one. This is LeetCode 735.

## Brute Force

Repeatedly scan the array left to right looking for an adjacent `positive, negative` pair. Resolve that single collision (the smaller explodes, equal sizes both explode, both survive otherwise is impossible since they'd have already collided), rebuild the array, and scan again from the start until no colliding pair remains.

Time Complexity: `O(n^2)` in the worst case, rescanning after every collision
Space Complexity: `O(n)`

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        List<Integer> list = new ArrayList<>();
        for (int a : asteroids) list.add(a);

        boolean collided = true;
        while (collided) {
            collided = false;
            for (int i = 0; i < list.size() - 1; i++) {
                if (list.get(i) > 0 && list.get(i + 1) < 0) {
                    int right = list.get(i), left = -list.get(i + 1);
                    if (right == left) {
                        list.remove(i + 1);
                        list.remove(i);
                    } else if (right > left) {
                        list.remove(i + 1);
                    } else {
                        list.remove(i);
                    }
                    collided = true;
                    break;
                }
            }
        }
        int[] result = new int[list.size()];
        for (int i = 0; i < result.length; i++) result[i] = list.get(i);
        return result;
    }
}
```

## Optimal Approach — Monotonic Stack

- The stack holds asteroids that are currently moving right, since those are the only ones still at risk of getting hit from the left later.
- A right-moving asteroid, or any asteroid when the stack is empty, just gets pushed, there's nothing for it to collide with yet.
- A left-moving asteroid can only collide with a right-moving asteroid sitting on top of the stack, so keep popping right-movers off the stack as long as they're smaller than the incoming left-mover; each popped one has exploded.
- If the top of the stack is exactly equal in size, both asteroids destroy each other, pop it and stop, nothing gets pushed.
- If the stack's top ends up strictly bigger (or the stack is empty, or the top is also left-moving), the incoming left-mover is the one that explodes, so it's simply not pushed.
- Every asteroid is pushed once and popped at most once, keeping the whole simulation linear despite the inner while loop.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        int n = asteroids.length;
        Stack<Integer> st = new Stack<>();

        for (int i = 0; i < n; i++) {
            if (asteroids[i] > 0 || st.isEmpty()) {
                st.push(asteroids[i]);
            } else {
                while (!st.isEmpty() && st.peek() > 0 && st.peek() < Math.abs(asteroids[i])) {
                    st.pop();
                }
                if (!st.isEmpty() && st.peek() == Math.abs(asteroids[i])) {
                    st.pop();
                } else {
                    if (st.isEmpty() || st.peek() < 0) {
                        st.push(asteroids[i]);
                    }
                }
            }
        }
        int[] result = new int[st.size()];
        for (int i = st.size() - 1; i >= 0; i--) {
            result[i] = st.pop();
        }
        return result;
    }
}
```
