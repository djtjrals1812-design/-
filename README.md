# -
2025/11월 
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Video;
using UnityEditor; // 파일 탐색기 열기용 (에디터 전용)

public class VideoPlayerController : MonoBehaviour
{
    [Header("🎥 Components")]
    public VideoPlayer videoPlayer;
    public RawImage videoScreen;
    public Button pickButton;

    private void Start()
    {
        // 1. 버튼 클릭 이벤트 연결 (파일 선택 시작)
        pickButton.onClick.AddListener(PickAndPlayVideo);

        // 2. 영상 준비 완료 이벤트 등록 (재생 시작 및 버튼 숨김 처리)
        videoPlayer.prepareCompleted += OnVideoPrepared;

        // 3. 영상 재생 종료 이벤트 등록 (버튼 다시 표시)
        videoPlayer.loopPointReached += OnVideoEnd;
    }

#if UNITY_EDITOR
    void PickAndPlayVideo()
    {
        // 파일 탐색기 열기
        string path = EditorUtility.OpenFilePanel("Select a video", "", "mp4,mov,avi");

        if (!string.IsNullOrEmpty(path))
        {
            Debug.Log("선택된 영상 경로: " + path);

            // Video Player의 Source를 URL 모드로 설정
            videoPlayer.source = VideoSource.Url;

            // 경로 지정 및 준비 시작
            videoPlayer.url = path;
            videoPlayer.Prepare();
        }
        else
        {
            Debug.Log("영상이 선택되지 않았습니다.");
        }
    }

    // 영상 준비 완료 후 호출
    void OnVideoPrepared(VideoPlayer vp)
    {
        // RawImage에 Video Player의 출력 텍스처 연결
        videoScreen.texture = vp.texture;

        // ⭐ 버튼 숨기기
        pickButton.gameObject.SetActive(false);

        vp.Play();
        Debug.Log("🎬 영상 재생 시작");
    }

    // ⭐ 영상 재생이 끝났을 때 호출
    void OnVideoEnd(VideoPlayer vp)
    {
        // 버튼 다시 표시
        pickButton.gameObject.SetActive(true);

        // (선택 사항) 영상 화면 초기화
        videoScreen.texture = null;

        Debug.Log("🛑 영상 재생 종료");
    }
#else
    // 빌드된 게임 환경에서는 파일 선택 기능이 작동하지 않습니다.
    void PickAndPlayVideo()
    {
        Debug.Log("⚠️ 현재 빌드 환경에서는 파일 선택 기능이 지원되지 않습니다.");
    }
#endif
}
