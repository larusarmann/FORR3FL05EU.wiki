# Skrifturnar mínar með íslenskum athugasemdum

1. [Camera Script](#Camera-Script)
1. [Game Manager](#Game-Manager)
1. [Game Over](#Game-over-script)
1. [Lykillin](#Key-Script)
1. [Main Menu](#Main-Menu-script)
1. [Monster Script](#Monster-script)
1. [Player Script](#Player-Script)

# Camera Script
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CameraScript : MonoBehaviour
{
    // Hluturinn sem að myndavélin eltir
    public Transform player;

    // hraðinn sem myndavélin hreyfist til að elta playerinn
    public float smoothSpeed = 0.125f;


    // hvar playerinn er í myndavélinni
    public Vector3 offset;

    void FixedUpdate()
    {
        // reiknar hvar myndavélin á að vera með þvi að bæta offset á staðsetningu playersins
        Vector3 desiredPosition = player.position + offset;
        Vector3 smoothedPosition = Vector3.Lerp(transform.position, desiredPosition, smoothSpeed);

        //setur staðsetninguna á myndavélinni að smoothed position
        transform.position = smoothedPosition;
    }
}
```

# Game Manager Script
```
using UnityEngine;
using UnityEngine.UI;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private int keys = 0;
    private Text keysText;

    void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;

        DontDestroyOnLoad(gameObject);
        keysText = GameObject.Find("KeysText").GetComponent<Text>();
        UpdateKeysText();
    }

    public void AddKey()
    {
        keys++;
        UpdateKeysText();
    }

    void UpdateKeysText()
    {
        keysText.text = "Keys: " + keys;
    }
}
```

# Game Over Script
```
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class GameOverScript : MonoBehaviour
{
    public Button startGameButton;
    public Button quitButton;

    void Start()
    {
        // finnur start game og quit takkana í senuni
        startGameButton = GameObject.Find("Start Game").GetComponent<Button>();
        quitButton = GameObject.Find("Quit").GetComponent<Button>();

        // bætir við listeners til að tékka hvort það sé búið að ýta á takkana
        startGameButton.onClick.AddListener(StartGame);
        quitButton.onClick.AddListener(QuitGame);
    }

    // Byrjar leikin
    void StartGame()
    {
        SceneManager.LoadScene("Level_1");
    }

    // Loadar MainMenu senunni
    void QuitGame()
    {
        SceneManager.LoadScene("MainMenu");
    }
}
``` 

# Key Script
```
using UnityEngine;

public class KeyScript : MonoBehaviour
{
    public GameObject Hurd;

    private void Start()
    {
        // Randomisar staðsetninguna á lyklinum
        bool isCollidingWithTilemap;
        do
        {
            float x = Random.Range(-16f, 40f);
            float y = Random.Range(-2f, 5f);
            transform.position = new Vector3(x, y, 0);
            isCollidingWithTilemap = GetComponent<Collider2D>().OverlapPoint(transform.position);
        } while (isCollidingWithTilemap || transform.position.y < -1.5f);
        // loopar áfram ef lykillin collidar við tilemappið eða fyrir neðan ground level
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        // chekkar hvort playerinn collidi við lykilinn
        if (other.CompareTag("Player"))
        {
            // nær í playerscript
            PlayerScript playerScript = other.gameObject.GetComponent<PlayerScript>();

            // Chekkar hvort playerinn sé með lykilinn
            if (!playerScript.HasKey())
            {
                // setur lykilinn í inventory
                playerScript.AddKey();

                // eyðileggur hurðina þegar hann snertir lykilinn
                GameObject hurdForeground = GameObject.Find("Hurd");
                if (hurdForeground != null)
                {
                    Destroy(hurdForeground);
                }

                // Sýnir í console að playerinn hafi pikkað upp lykilinn
                Debug.Log("Player picked up the key!");

                // eyðileggur lykilinn
                Destroy(gameObject);
            }
        }
    }
}
```

# Main Menu Script
```
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class MainMenuScript : MonoBehaviour
{
    public Button startGameButton;
    public Button quitButton;

    void Start()
    {
        // Finnur takkana í senunni
        startGameButton = GameObject.Find("Start Game").GetComponent<Button>();
        quitButton = GameObject.Find("Quit").GetComponent<Button>();

        // bætir við Listeners til að chekka hvort það hafi verið ýtt á takkan
        startGameButton.onClick.AddListener(StartGame);
        quitButton.onClick.AddListener(Quit);
    }

    void StartGame()
    {
        // Hleður fyrstu senunni
        SceneManager.LoadScene("Level_1");
    }

    void Quit()
    {
        // hættir í leiknum
        #if UNITY_EDITOR
            UnityEditor.EditorApplication.isPlaying = false;
        #else
            Application.Quit();
        #endif
    }
}
```

# Monster Script
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MonsterScript : MonoBehaviour
{
    // objectið sem monsterið eltir
    public Transform player;

    // hraðinn sem monsterið er með
    public float speed = 2.0f;

    // hoppkraftur monstersins
    public float jumpForce = 300.0f;

    // tími sem tekur aður enn að monsterið verður hraðara
    public float speedIncreaseInterval = 5.0f;

    // hversu mikill hraði bætist á monsterið
    public float speedIncreaseAmount = 0.5f;

    private SpriteRenderer spriteRenderer;
    private Animator animator;

    void Start()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
        animator = GetComponent<Animator>();
        // hækkar hraðan
        InvokeRepeating("IncreaseSpeed", speedIncreaseInterval, speedIncreaseInterval);
    }

    void Update()
    {
        // reiknar hvaða átt monsterið á að snúa
        Vector3 direction = (player.position - transform.position).normalized;

        // chekkar hvort það sé obstacle fyrir framan monsterið
        Collider2D[] colliders = Physics2D.OverlapBoxAll(transform.position + direction, new Vector2(0.2f, 0.6f), 0);
        bool isObstacleInFront = false;
        foreach (Collider2D collider in colliders)
        {
            if (collider.gameObject.CompareTag("Obstacle"))
            {
                isObstacleInFront = true;
                break;
            }
        }

        // færir monsterið í átt að playerinum
        if (isObstacleInFront)
        {
            // hoppar yfir obstacle
            Rigidbody2D rb = GetComponent<Rigidbody2D>();
            rb.AddForce(new Vector2(0, jumpForce));
            animator.SetTrigger("Jump");
        }
        else
        {
            // færa skrimslið að playerinum
            transform.position += direction * speed * Time.deltaTime;
        }

        // flippar monsterinu eftir hvaða átt monsterið er að hreyfast
        if (direction.x > 0)
        {
            spriteRenderer.flipX = false;
        }
        else if (direction.x < 0)
        {
            spriteRenderer.flipX = true;
        }
    }

    // gerir skrimslið hraðara
    void IncreaseSpeed()
    {
        speed += speedIncreaseAmount;
    }
}
```

# Player Script
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class PlayerScript : MonoBehaviour
{
    public float speed = 5.0f;
    public float jumpForce = 10.0f;
    public float groundCheckDistance = 0.1f;
    public float deathHeight = -25f;
    public float groundCheckOffset = 0.05f;
    public LayerMask groundLayer;
    public int startingLives = 3;
    public Material flashMaterial;
    public float invincibilityDuration = 1f;

    private Rigidbody2D rb;
    private bool isGrounded;
    private BoxCollider2D boxCollider;
    private SpriteRenderer spriteRenderer;
    private int lives;
    private Text livesText;
    private bool hasKey = false;
    private bool isFlashing = false;
    private bool isInvincible = false;

    void Start()
    {
    rb = GetComponent<Rigidbody2D>();
    boxCollider = GetComponent<BoxCollider2D>();
    spriteRenderer = GetComponent<SpriteRenderer>();
    // setur hversu mörg líf hann byrjar me og finnur textan á canvasinu
    lives = startingLives;
    livesText = GameObject.Find("LivesText").GetComponent<Text>();

    // uppfærir líf textan til að sýna hversu mörg líf hann byrjar með
    UpdateLivesText();
}

void Update()
{
    float horizontalInput = Input.GetAxis("Horizontal");

    rb.velocity = new Vector2(horizontalInput * speed, rb.velocity.y);

    // flippar playerinum eftir þvi hvaða átt hann snýr
    if (horizontalInput > 0)
    {
        spriteRenderer.flipX = false;
    }
    else if (horizontalInput < 0)
    {
        spriteRenderer.flipX = true;
    }

    // ef playerinn er ekki ódrepanlegur og blikkandi, setur material playersins í flash material
    if (!isInvincible && isFlashing)
    {
        spriteRenderer.material = flashMaterial;
    }

    Vector2 raycastOrigin = boxCollider.bounds.center - new Vector3(0, boxCollider.bounds.extents.y - groundCheckOffset, 0);

    // tjekka hvort playerinn sé á tilemapinu
    RaycastHit2D hit = Physics2D.Raycast(raycastOrigin, Vector2.down, boxCollider.bounds.extents.y + groundCheckDistance, groundLayer);
    isGrounded = hit.collider != null;

    // ef playerinn er á tilemapinu og það er ýtt á jump takkan, þá hoppar playerinn
    if (isGrounded && (Input.GetKeyDown(KeyCode.UpArrow) || Input.GetKeyDown(KeyCode.W)))
    {
        rb.velocity = new Vector2(rb.velocity.x, jumpForce);
    }

    // ef playerinn dettur undir death height þá loadar gameover senan
    if (transform.position.y < deathHeight)
    {
        SceneManager.LoadScene("GameOver");

        // uppfærir lífatextan til að displaya núverandi líf
        UpdateLivesText();
    }

    if (SceneManager.GetActiveScene().name == "Level_2" && transform.position.x >= 42)
    {
        SceneManager.LoadScene("Vannst");
    }

    // ef playerinn reachar endan af levelinu þá loadar næsta level
    if (transform.position.x >= 43)
    {
        SceneManager.LoadScene("Level_2");
    }

    // ef playerinn blikkar, set materialið á flash material
    if (isFlashing)
    {
        spriteRenderer.material = flashMaterial;
    }
}

    private void OnCollisionEnter2D(Collision2D other)
{
    if (other.gameObject.CompareTag("Monster"))
    {
        // minnkar líf playersins um 1
        lives--;

        //chekkar hvort playerinn eigi líf eftir
        if (lives <= 0)
        {
            // Loadar "GameOver" senuni
            SceneManager.LoadScene("GameOver");
        }
        else
        {
            // Respawnar monsterið
            other.gameObject.transform.position = new Vector3(-15, -2, 0);

            // gerir playerinn ódrepanlegan í 1 sekundu
            StartCoroutine(InvincibilityCoroutine());
        }

        UpdateLivesText();
    }
}

IEnumerator InvincibilityCoroutine()
{
    isInvincible = true;

    yield return new WaitForSeconds(1f);

    isInvincible = false;
}

IEnumerator FlashPlayer()
{
    isFlashing = true;

    Material originalMaterial = spriteRenderer.material;

    spriteRenderer.material = flashMaterial;

    yield return new WaitForSeconds(0.1f);

    spriteRenderer.material = originalMaterial;

        isFlashing = false;
}

public bool HasKey()
{
    
    return hasKey;
}

public void AddKey()
{
    hasKey = true;
}

void UpdateLivesText()
{
    livesText.text = "Líf: " + lives;
}
}

```