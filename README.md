# Q2 – Box Overlay with Notification Badge  

---

**Goal**
Create a **profile picture** with a **notification badge** using Jetpack Compose.
Requirements:
1. Use **Box** to overlay the badge on top of the profile picture.  
2. Align the badge to the **bottom-end corner** using `Modifier.align(Alignment.BottomEnd)`. 
3. Add a **toggle button** to show/hide the badge.

## How it works
1. Box stacks children: first the Image (avatar), then the badge on top.
2. Badge is a small circle Box with CircleShape + background(Color.Red) and a number Text.
3. Position badge via .align(Alignment.BottomEnd) inside the Box.
4. A var showBadge by remember { mutableStateOf(true) } toggles visibility with a Button.
