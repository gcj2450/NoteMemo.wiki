
using System.Collections.Generic;
using UnityEngine;

public class FaceBlendShapeController : MonoBehaviour
{
    // Assign your SkinnedMeshRenderer in Unity
    public SkinnedMeshRenderer faceMeshRenderer;

    // Map MediaPipe landmarks to Unity blendshapes
    private Dictionary<string, int> blendShapeMap;

    void Start()
    {
        // Assuming your model has these blendshapes; adjust according to your model
        blendShapeMap = new Dictionary<string, int>
        {
            {"mouthSmile", faceMeshRenderer.sharedMesh.GetBlendShapeIndex("Smile")},        // Smile blendshape
            {"mouthOpen", faceMeshRenderer.sharedMesh.GetBlendShapeIndex("MouthOpen")},      // Mouth open blendshape
            {"eyeBlinkLeft", faceMeshRenderer.sharedMesh.GetBlendShapeIndex("EyeBlink_L")},  // Left eye blink blendshape
            {"eyeBlinkRight", faceMeshRenderer.sharedMesh.GetBlendShapeIndex("EyeBlink_R")}  // Right eye blink blendshape
        };
    }

    public void UpdateBlendShapes(float[] faceLandmarks)
    {
        if (faceLandmarks.Length != 468 * 3)
        {
            Debug.LogError("Invalid face landmarks array size.");
            return;
        }

        // Example: Calculate smile blendshape based on the distance between mouth corner points
        float mouthSmileWeight = CalculateMouthSmileWeight(faceLandmarks);
        faceMeshRenderer.SetBlendShapeWeight(blendShapeMap["mouthSmile"], mouthSmileWeight);

        // Example: Calculate mouth open blendshape based on the distance between upper and lower lip points
        float mouthOpenWeight = CalculateMouthOpenWeight(faceLandmarks);
        faceMeshRenderer.SetBlendShapeWeight(blendShapeMap["mouthOpen"], mouthOpenWeight);

        // Example: Calculate eye blink blendshapes based on the distance between upper and lower eyelid points
        float eyeBlinkLeftWeight = CalculateEyeBlinkWeight(faceLandmarks, true); // Left eye
        float eyeBlinkRightWeight = CalculateEyeBlinkWeight(faceLandmarks, false); // Right eye
        faceMeshRenderer.SetBlendShapeWeight(blendShapeMap["eyeBlinkLeft"], eyeBlinkLeftWeight);
        faceMeshRenderer.SetBlendShapeWeight(blendShapeMap["eyeBlinkRight"], eyeBlinkRightWeight);
    }

    private float CalculateMouthSmileWeight(float[] landmarks)
    {
        // Indices for corners of the mouth
        Vector3 mouthCornerLeft = new Vector3(landmarks[61 * 3], landmarks[61 * 3 + 1], landmarks[61 * 3 + 2]);
        Vector3 mouthCornerRight = new Vector3(landmarks[291 * 3], landmarks[291 * 3 + 1], landmarks[291 * 3 + 2]);

        float mouthWidth = Vector3.Distance(mouthCornerLeft, mouthCornerRight);
        return Mathf.Clamp(mouthWidth * 10, 0, 100); // Adjust scale for your model
    }

    private float CalculateMouthOpenWeight(float[] landmarks)
    {
        // Indices for upper and lower lip
        Vector3 upperLip = new Vector3(landmarks[13 * 3], landmarks[13 * 3 + 1], landmarks[13 * 3 + 2]);
        Vector3 lowerLip = new Vector3(landmarks[14 * 3], landmarks[14 * 3 + 1], landmarks[14 * 3 + 2]);

        float mouthOpen = Vector3.Distance(upperLip, lowerLip);
        return Mathf.Clamp(mouthOpen * 20, 0, 100); // Adjust scale for your model
    }

    private float CalculateEyeBlinkWeight(float[] landmarks, bool isLeftEye)
    {
        int eyeTopIndex = isLeftEye ? 159 : 386;   // Adjust these based on the landmarks
        int eyeBottomIndex = isLeftEye ? 145 : 374;

        Vector3 eyeTop = new Vector3(landmarks[eyeTopIndex * 3], landmarks[eyeTopIndex * 3 + 1], landmarks[eyeTopIndex * 3 + 2]);
        Vector3 eyeBottom = new Vector3(landmarks[eyeBottomIndex * 3], landmarks[eyeBottomIndex * 3 + 1], landmarks[eyeBottomIndex * 3 + 2]);

        float eyeOpenDistance = Vector3.Distance(eyeTop, eyeBottom);
        return Mathf.Clamp(100 - (eyeOpenDistance * 100), 0, 100); // Invert to simulate "blink"
    }
}
