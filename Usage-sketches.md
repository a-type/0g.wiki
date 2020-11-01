These are just ideas about possible usage...

```tsx
const body = useBody(...);
const collisions = useCollisions(body);

const wallGrab = useWallGrab();
const launch = useLaunch();

// connect up everything (??)
useEffect(() => {
  body.self.to(collisions.body);
  body.self.to(launch.body);
  body.self.to(wallGrab.body);
  collisions.contacts.to(wallGrab.contacts);
  wallGrab.grabbing.to(launch.enabled);
}, [body, collisions, wallGrab, launch]);
```

```tsx
const entity = useEntity({
  position: new Vector2(0, 0),
  rotation: 0,
  isGrabbing: false,
  contacts: new Set<Concact>(),
});

useBody(entity);
useCollisions(entity);
useWallGrab(entity);
useLaunch(entity);

const ref = useMeshRef(entity);

return (
  <mesh ref={ref} />
);
```