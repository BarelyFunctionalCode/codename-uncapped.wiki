# Movement Code
[Reference](https://github.com/GarageGames/Torque3D/blob/fcac140405b2fbe7c54e7a2dc6e3b10b79c8983f/Engine/source/T3D/player.cpp#L2485)

## Get movement input direction (Done)

## Apply gravity (Done in unity physics engine)

## Get ground info (contact points, normal, distance to ground, etc.) (Kinda done)

## Apply running force with max acceleration cap
```cpp
    if ( pvl )
        pv *= moveSpeed / pvl;
    VectorF runAcc = pv - (mVelocity + acc);
    F32 runSpeed = runAcc.len();
    maxAcc = (mDataBlock->runForce / getMass()) * TickSec;
    if (runSpeed > maxAcc)
        runAcc *= maxAcc / runSpeed;
    acc += runAcc;
```

## Apply air control force
```cpp
    VectorF pv;
    pv = moveVec;
    F32 pvl = pv.len();

    if (pvl)
        pv *= moveSpeed / pvl;

    VectorF runAcc = pv - acc;
    runAcc.z = 0;
    runAcc.x = runAcc.x * mDataBlock->airControl;
    runAcc.y = runAcc.y * mDataBlock->airControl;
    F32 runSpeed = runAcc.len();
    // We don't test for sprinting when performing air control
    F32 maxAcc = (mDataBlock->runForce / getMass()) * TickSec * 0.3f;

    if (runSpeed > maxAcc)
        runAcc *= maxAcc / runSpeed;

    acc += runAcc;
```

## Apply Skiing force with max acceleration cap ?

## Apply jetting force with max acceleration cap ?
I can imagine similar code to this jet jumping. Probably need to add case for being at max speed.
```cpp
    F32 zSpeedScale = mVelocity.z;

    if (zSpeedScale <= mDataBlock->jetMaxJumpSpeed)
    {
       zSpeedScale = (zSpeedScale <= mDataBlock->jetMinJumpSpeed)? 1:
       1 - (zSpeedScale - mDataBlock->jetMinJumpSpeed) / (mDataBlock->jetMaxJumpSpeed - mDataBlock->jetMinJumpSpeed);

       F32 impulse = mDataBlock->jetJumpForce / getMass();
       acc.z += mJumpSurfaceNormal.z * impulse * zSpeedScale;
    }
```

## Apply forces for physics objects (Done in unity physics engine)

## Apply horizontal and verticle resistance
Maybe move this code to the top and manually apply drag directly after?

DON'T FORGET TO APPLY DELTA TIME
```cpp
    if(hvel > mDataBlock->horizResistSpeed)
    {
        F32 speedCap = hvel;
        if(speedCap > mDataBlock->horizMaxSpeed)
            speedCap = mDataBlock->horizMaxSpeed;
        speedCap -= mDataBlock->horizResistFactor * TickSec * (speedCap - mDataBlock->horizResistSpeed);
        F32 scale = speedCap / hvel;
        mVelocity.x *= scale;
        mVelocity.y *= scale;
    }
    if(mVelocity.z > mDataBlock->upResistSpeed)
    {
        if(mVelocity.z > mDataBlock->upMaxSpeed)
            mVelocity.z = mDataBlock->upMaxSpeed;
        mVelocity.z -= mDataBlock->upResistFactor * TickSec * (mVelocity.z - mDataBlock->upResistSpeed);
    }
```

## Apply drag (Done in unity physics engine)
If done manually
```cpp
    mVelocity -= mVelocity * mDrag * TickSec;
```