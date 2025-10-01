Waypoints tell the player where exactly in the world something is, like an objective.

Waypoints are great for giving specific directions to a player for interactions, and can also provide GPS direction.


You can create a simple waypoint with the code below:
`new WaypointMarker("DEFEND", new Vector3(1, 2, 3));`

Visual Example:
<img width="715" height="469" alt="image" src="https://github.com/user-attachments/assets/641a80c8-be7b-42d6-b986-93ccbe5f81cd" />


You can optionally provide a GPSMarker class object to show a GPS route on the map to the waypoint objective. You can also reduce the render distance of the Waypoint marker if you only want the marker to show when the player is close to that point.

Waypoints can be removed manually with `DestroyWaypoint()`. If you want to temporarily hide a waypoint (without destroying it) you can use `SetWaypointActive(false)` to control its visibility.

