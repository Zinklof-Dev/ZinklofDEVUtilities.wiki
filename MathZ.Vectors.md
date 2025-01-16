<h1 align="center">MathZ.Vectors</h1>
This class contains a bunch of misc functions, which, as the name suggests, perform vector math. The main use of this class is the SqrDist functions which are akin to Vector3.Distance and its cousins, but skips the square root, which makes it a little less expensive if you need to run it often.

## SqrDist3(Vector3 a, Vector3 b)
This is the main purpose of the MathZ class, it's a small optimization, in comparison to just doing Vector3.Distance, but every milisecond counts if you ask me.

<p>Input(s): Vector3 a, Vector3 b (the two vectors to compare)</p>
<p>out(s): returns double equivalent to the square distance between the two vectors.</p>

    // This function returns the square distance between two vectors
    using UnityEngine;
    using ZinklofDev.Utils.MathZ;
    
    public class Example
    {
        public bool WithinDist(float dist)
        {
            Vector3 a = new Vector3(6, 5, 15);
            Vector3 b = new Vector3(7, -6, -3);
            
            vector3 ans = Vectors.SqrDist3(a, b); // ans would compute to 446
            if (ans < (dist * dist))
            {
                return true;
            }
            else
                return false;
        }
    }
[Source](https://github.com/Zinklof-Dev/ZinklofDEVUtilities/blob/main/Utils/MathZ/Vectors.cs#L37)