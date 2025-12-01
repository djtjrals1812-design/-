using UnityEngine;
using UnityEngine.UI;

public class WebCamController : MonoBehaviour
{
    // Inspector에서 Raw Image 컴포넌트를 연결할 변수
    public RawImage displayImage; 

    private WebCamTexture webcamTexture;

    void Start()
    {
        // 1. 카메라 장치 확인
        WebCamDevice[] devices = WebCamTexture.devices;
        
        if (devices.Length == 0)
        {
            Debug.LogError("카메라 장치를 찾을 수 없습니다.");
            return;
        }

        // 2. 사용할 카메라 선택 (첫 번째 카메라 사용)
        string camName = devices[0].name;

        // 3. WebCamTexture 생성 (해상도는 노트북 성능에 맞춰 조정 가능)
        webcamTexture = new WebCamTexture(camName, 1280, 720, 30);

        // 4. RawImage에 텍스처 연결
        displayImage.texture = webcamTexture;

        // 5. 카메라 시작
        webcamTexture.Play();
        Debug.Log($"카메라 재생 시작: {camName}");

        // (선택 사항) 화면이 돌아갈 경우를 대비한 기본적인 보정
        if (webcamTexture.videoVerticallyMirrored)
        {
            // 좌우 반전 보정 (필요한 경우에만)
            displayImage.rectTransform.localEulerAngles = new Vector3(0, 0, 180);
        }
    }
    
    // 컴포넌트나 오브젝트가 비활성화될 때 카메라를 끕니다.
    private void OnDisable()
    {
        if (webcamTexture != null && webcamTexture.isPlaying)
        {
            webcamTexture.Stop();
        }
    }
}
