# BASE PLAYER

## Drag Related Variables
`drag = 0.004` Drag for running or jetting above 10 meters

`airCushionDrag = 0.00275` This is probably what the rigidbody drag should be when in the air between 0-10 meters from the ground

`airCushionHeight = 10.0`

## Jet Acceleration Resistance
```
horizontalJetResistance = 0.0017
horizontalJetResistanceFactor = 1.8
verticalJetResistance = 0.0006
verticalJetResistanceFactor = 1.8
overdriveJetResistance = 0.00012
overdriveJetResistanceFactor = 1.95
```
Not sure what these are used for yet

## Jet/Ski Acceleration Scaling
```
jetAirMoveMinSpeed = 5
jetAirMoveMaxSpeed = 1000
jetAirMoveMaxAccelFactor = 1.5
jetSkateMinSpeed = 10
jetSkateMaxSpeed = 1000
jetSkateMaxAccelFactor = 3
```
Probably used for scaling the final velocity vectors? Acceleration fast at first and decreasing when you are at a higher velocity.
```
# pseudocode
speedMultiplier = lerp(maxAccelFactor, 0f, (speed - minSpeed) / maxSpeed)
speed *= speedMultiplier
```

## Air control
```
useDirectionalAirControl = false
directionalAirControlK = 32
directionalAirControlForce = 275
```
The `...K` variable leads me to believe this is for a terminal velocity formula $\vec{v}_\mathrm{T}= \frac{m\vec{a}}{k}.$ where ${m}$ = mass, $\vec{a}$ = acceleration vector, and ${k}$ is just a constant based on various physical properties of the object and medium. [Reference](https://www.studysmarter.us/explanations/physics/kinematics-physics/air-resistance/#:~:text=Air%20Resistance%20Free%20Body%20Diagram)

So this would probably be used like `rb.AddForce((movementVector * directionalAirControlForce) / directionalAirControlK)`

### also air control?
`airControl = 1.0`








***
***
***

# Not Looked at Yet
```
// camera
cameraMaxDist = 4.5;          // third person camera distance
cameraMinDist = 0.2;          // closest the camera can be in third person
cameraDefaultFov = 110.0;     // field of view for cameras on this player (degrees)
cameraMinFov = 5.0;           // minimum field of view for cameras on this player (degrees)
cameraMaxFov = 140.0;         // maximum field of view for cameras on this player (degrees)
minLookAngle = -1.57;         // lowest look angle (radians)
maxLookAngle = 1.57;          // highest look angle (radians)
maxFreelookAngle = 0;         // field of view angle when free looking (radians)


takesFallingDamage = true; // this is a dynamic field
fallDamageScale = 0.55; //0.53;
fallDamageCurve = 2.7; //2.65; 
fallDamageZBias = 0.6; //0.7;
fallDamageMinSpeed = 50;
fallDamageBBMultiplier = 0.8;

// healing
autohealRate = 6.25;
autohealGroundHeight = 0.4;
autohealDamageDelay = 5000;

// cooling
coolingRate = 10;
velocityCooling = 0.25;

// impact camera shake
groundImpactMinSpeed = 20;
groundImpactShakeFreq = "100 100 100";
groundImpactShakeAmp = "0.075 0.081 0.08";
groundImpactShakeDuration = 0.2;
groundImpactShakeFalloff = 2;

// impact recovery
minImpactSpeed = 20;
recoverDelay = 5;

// jumping
jumpForce = 2000;
jumpSurfaceAngle = 80;
jumpDelay = 0;
minJumpSpeed = 10;
maxJumpSpeed = 15;

// energy
maxEnergy = 40;               // amount of energy
rechargeRate = 6.875;           // energy recharge rate
groundRechargeRate = 12.5;      // on-ground recharge rate (ADDITIVE WITH RECHARGERATE!!)
jetUpEnergyDrain = 22.5
jetDownEnergyDrain = 21.875
jetSkateEnergyDrain = 4.6875

// Overdrive
overdriveSpeedZBias = 0.3;
overdriveEnterSpeed = 88.0;
overdriveExitSpeed = 78;
overdriveInitialForceDuration = 2000.0;
overdriveInitialForce = 220.0;
overdriveForce = 160.0;
overdriveDamage = 18.75;
overdriveEnergyDrain = 1000.0;
overdriveIsContagious = true;
overdriveForceRadius = 10;
overdriveForceScale = 1;
overdriveForceScaleAhead = 1;
overdriveForceScaleBehind = 1;
overdriveForceScaleAlong = 1;
overdriveForceScaleAgainst = 1;
overdriveFOV = 25.0;
heatShellDataBlock = PlayerHeatShell;
overdriveExplosionDamage = 30;
overdriveExplosionRadius = 15;
overdriveExplosionInnerRadius = 5;
areaImpulse = 0;

// spawning
respawnTimeout = 4000;
suicideRespawnTimeout = 4000;

// bounds
boundingBox = "2.1 2.1 2.8";
boxOffset = "0.0 0.0 0.0";
pickupRadius = 0.75;

# OUTRIDER

maxForwardSpeed = 20;
maxBackwardSpeed = 20;
maxSideSpeed = 20;
dodgeImpulse = 15000;

// overdrive resistance
overdriveJetResistance = 0.00008;
overdriveJetResistanceFactor = 1.95;

// gameplay changes for Outrider
mass = 75;
maxDamage = 75; //70;
overdriveDamage = 15.625;
overdriveKillsEnergy = true;
jetUpForceZ = 7031.25;
jetDownForceZ = 5156.25;

fallDamageBBMultiplier = 0.7;

// lowered max energy
maxEnergy = 33;
rechargeRate = 5.625;
groundRechargeRate = 12.5;
```