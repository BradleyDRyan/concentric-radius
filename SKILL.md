---
name: concentric-radius
description: Use when nesting elements that both have border radius — cards inside panels, content inside shells, buttons inside rounded containers. Applies any time an inner rounded element sits inside an outer rounded element with padding between them.
---
# Concentric Border Radius

When a rounded element sits inside another rounded element, their corners must track concentrically. The inner radius is always smaller than the outer radius by the amount of padding between them.

## The formula

```
inner_radius = outer_radius - padding
```

If the result is zero or negative, the inner element should have no border radius.

## Why

When inner and outer radii are the same, the inner corners look too round — the curves diverge instead of running parallel. The gap between the two curves widens at the corners and looks uneven compared to the straight edges.

When the inner radius is reduced by the padding amount, both curves trace the same center point. The visual gap between them stays consistent all the way around — same spacing on the straights, same spacing on the corners.

## Examples

**Content panel inside an app shell:**
```
Shell:    border-radius: 8px,  padding: 8px
Content:  border-radius: 0px   (8 - 8 = 0)
```

**Card inside a padded container:**
```
Container:  border-radius: 16px,  padding: 8px
Card:       border-radius: 8px    (16 - 8 = 8)
```

**Button inside a rounded toolbar:**
```
Toolbar:  border-radius: 12px,  padding: 4px
Button:   border-radius: 8px    (12 - 4 = 8)
```

**Input inside a rounded form group:**
```
Form group:  border-radius: 10px,  padding: 6px
Input:       border-radius: 4px    (10 - 6 = 4)
```

## Rules

1. Always apply the formula. Never use the same border radius on both parent and child.
2. When `outer_radius - padding ≤ 0`, use `border-radius: 0` on the inner element.
3. The formula applies to every level of nesting. If there are three levels, compute from the outside in — each level subtracts its parent's padding.
4. Padding means the space between the inner element's border-box and the outer element's border-box. If the spacing comes from margin on the inner element instead of padding on the outer, use the margin value.
