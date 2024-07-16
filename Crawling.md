# 크롤링 관련

# BeautifulSoup vs Selenium

## BeautifulSoup

<aside>
🪄 장점
- 가볍고 빠름
- 단순 HTML 파싱에 적합
- 추가적인 브라우저 드라이버가 필요하지 않음

단점
-자바스크립트를 통한 동적 콘텐츠 로딩을 처리할 수 없음
-정적 페이지에만 적합

</aside>

## Selenium

<aside>
🪄 장점
- 자바스크립트를 통한 동적 콘텐츠 로딩 처리 가능
- 실제 브라우저를 통해 페이지를 렌더링하므로 모든 웹 요소를 가져올 수 있음

단점
-무겁고 속도가 느림
-브라우저 드라이버가 필요함

</aside>

- 브라우저 드라이버란?
→자동화된 브라우저 테스트를 위해 사용되는 소프트웨어 도구이다.
 브라우저 드라이버는 웹 브라우저와 테스트 스크립트(예: Selenium 같은 테스트 프레임워크) 간의 상호 작용을 가능하게 해준다.
 이를 통해 테스트 스크립트가 웹 브라우저를 제어하고, 사용자 동작을 시뮬레이션하며, 웹 애플리케이션의 기능을 자동으로 테스트할 수 있습니다.

# 크롤링 단계

### 0.vscode , python 설치 후 환경변수 편집, pip 설치

### 1. Python 및 pip 설치 확인

![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled.png)

### 2. Python 가상 환경 설정

- 프로젝트 폴더를 생성 후 이동

```bash
mkdir my_project
cd my_project
```

- 가상 환경을 생성하고 활성화

```bash
# 가상 환경 생성 (Windows)
python -m venv venv(py -m venv venv)

# 가상 환경 활성화 (Windows)
venv\Scripts\activate

# 가상 환경 활성화 (macOS/Linux)
source venv/bin/activate
```

### 3. Selenium 설치

```bash
pip install selenium(py -m pip install selenium)
```

### 4. ChromeDriver 다운로드 및 설정

- 현재 사용하고 있는 chrome 버전에 맞춰서 드라이버를 다운로드

### 5. VS Code 에서 python 코드 작성

![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled%201.png)

### 6. 코드 실행

```bash
py yourfilename.py(python yourfilename.py)
```

### 7. 결과 확인

![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled%202.png)

# 크롤링 테스트

### 1. 날짜 관련 항목 크롤링

```bash
from selenium import webdriver
from selenium.webdriver.common.by import By
import time

# Chrome 브라우저 실행
driver = webdriver.Chrome()

# 테스트할 날짜 URL
url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-14'

driver.get(url)

# 페이지 로딩 대기(고정 대기)
time.sleep(15)   

try:
    # 날짜 정보 요소 확인
    date_element = driver.find_element(By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm')
    if date_element:
        game_date = date_element.text.strip()
        print(f"Game Date: {game_date}")
    else:
        print("No date found")

except Exception as e:
    print(f"An error occurred: {e}")

driver.quit()

```

- 결과
    
    ![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled%203.png)
    

결과가 나온 이유? 
find element 처리가 되어 있음 >> find elements 처리를 해야 모든 날짜 정보를 가져올 수 있다.

```bash
from selenium import webdriver
from selenium.webdriver.common.by import By
import time

# Chrome 브라우저 실행
driver = webdriver.Chrome()

# 테스트할 날짜 URL
url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-14'

driver.get(url)

# 페이지 로딩 대기
time.sleep(15)  

try:
    # 날짜 정보 요소 확인
    date_elements = driver.find_elements(By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm')
    if date_elements:
        for date_element in date_elements:
            game_date = date_element.text.strip()
            print(f"Game Date: {game_date}")
    else:
        print("No date found")

except Exception as e:
    print(f"An error occurred: {e}")

driver.quit()

```

- 결과
    
    ![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled%204.png)
    

개선사항:  페이지 로딩을 고정대기 방식으로 하여 구현은 간단하지만 비효율적임

필요한 시간보다 길게 설정 하면 시간이 낭비되고, 짧게 설정하면 데이터를 놓칠수 잇음

따라서 명시적 대기 방식으로 바꿔주는 것이 더 효율적이고 정확성을 높일 수 있다.

```bash
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Chrome 브라우저 실행
driver = webdriver.Chrome()

# 테스트할 특정 날짜 URL
url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-14'

# URL 열기
driver.get(url)

try:
    # 명시적 대기: 날짜 정보 요소가 로드될 때까지 대기
    date_elements = WebDriverWait(driver, 20).until(  # 최대 20초동안 대기
        EC.presence_of_all_elements_located((By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm')) # 지정된 css 선택자에 해당하는 모든 요소가 페이지에 존재할 때까지 대기
    )

    # 날짜 정보 요소 확인
    if date_elements:
        for date_element in date_elements:
            game_date = date_element.text.strip()
            print(f"Game Date: {game_date}")
    else:
        print("No date found")

except Exception as e:
    print(f"An error occurred: {e}")

# 브라우저 닫기
driver.quit()

```

- 결과
    
    ![Untitled](%E1%84%8F%E1%85%B3%E1%84%85%E1%85%A9%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC%20%E1%84%80%E1%85%AA%E1%86%AB%E1%84%85%E1%85%A7%E1%86%AB%20862f8d4751b146bd95867fe75a7d4a72/Untitled%205.png)
    

<aside>
🪄 명시적 대기를 사용하면 페이지 로딩 시간에 맞춰 적절하게 대기할 수 있어 효율적이고 신뢰성있는 크롤링이 가능하다.
페이지가 완전히 로딩 된 후에만 데이터를 가져올 수 있으므로 데이터를 놓치지 않고 정확하게 크롤링도 가능하다.

</aside>

### 2.날짜 + 해당일의 경기 시간 까지 크롤링

- 전체 코드
    
    ```python
    from selenium import webdriver
    from selenium.webdriver.common.by import By
    from selenium.webdriver.support.ui import WebDriverWait
    from selenium.webdriver.support import expected_conditions as EC
    
    def setup_driver():
        options = webdriver.ChromeOptions()
        driver = webdriver.Chrome(options=options)
        return driver
    
    def get_all_game_info(driver):
        all_game_data = []
    
        try:
            # 명시적 대기: 날짜 정보 요소가 로드될 때까지 대기
            date_elements = WebDriverWait(driver, 20).until(
                EC.presence_of_all_elements_located((By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm'))
            )
    
            # 각 날짜의 경기 정보 수집
            for date_element in date_elements:
                game_date = date_element.text.strip()
                print(f"Game Date: {game_date}")
    
                games_container = date_element.find_element(By.XPATH, '../../..')
                time_elements = games_container.find_elements(By.CSS_SELECTOR, '.MatchBox_time__nIEfd')
    
                game_times = []
                for index, time_element in enumerate(time_elements, start=1):
                    time_text = time_element.text.strip() if time_element else 'No time found'
                    game_times.append(f"Game {index}: {time_text}")
    
                all_game_data.append({
                    "date": game_date,
                    "times": game_times
                })
    
        except Exception as e:
            print(f"An error occurred while retrieving game info: {e}")
    
        return all_game_data
    
    def main():
        url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-12'
        driver = setup_driver()
        driver.get(url)
    
        all_game_data = get_all_game_info(driver)
    
        driver.quit()
    
        # 결과 출력
        for data in all_game_data:
            print(f"Game Date: {data['date']}")
            for game_time in data['times']:
                print(game_time)
    
    if __name__ == "__main__":
        main()
    
    ```
    

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

def setup_driver():
    options = webdriver.ChromeOptions()
    options.add_argument("--headless")  # 브라우저 창을 띄우지 않고 실행
    driver = webdriver.Chrome(options=options)
    return driver

```

- `setup_driver` 함수는 크롬 드라이버를 설정한다.

```python
def get_all_game_info(driver):
    all_game_data = []

    try:
        # 명시적 대기: 날짜 정보 요소가 로드될 때까지 대기
        date_elements = WebDriverWait(driver, 20).until(
            EC.presence_of_all_elements_located((By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm'))
        )

```

- `get_all_game_info` 함수는 모든 날짜의 경기 정보를 수집한다.
- `WebDriverWait`을 사용하여 `.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm` 클래스에 해당하는 날짜 정보가 로딩될 때까지 최대 20초 정도 대기합니다.  요소가 로딩되지 않아 발생하는 오류를 방지할 수 있다.(명시적 대기)

```python
        # 각 날짜의 경기 정보 수집
        for date_element in date_elements:
            game_date = date_element.text.strip()
            print(f"Game Date: {game_date}")
            

            #date_element의 조상 요소로 이동하여 games_container 설정
            games_container = date_element.find_element(By.XPATH, '../../..')
            
            #games_container 내에서 시간 정보 찾기
            time_elements = games_container.find_elements(By.CSS_SELECTOR, '.MatchBox_time__nIEfd')

```

- 각 날짜 정보 요소에 대해 `game_date`를 추출한다.
- game_container는 date_element에서 3단계 위로 올라가서 찾은 요소이다.

```python
            game_times = []
            for index, time_element in enumerate(time_elements, start=1):
                time_text = time_element.text.strip() if time_element else 'No time found'
                game_times.append(f"Game {index}: {time_text}")

            all_game_data.append({
                "date": game_date,
                "times": game_times
            })

```

- `time_elements` 내의 각 경기 시간 요소에 대해 `game_times` 리스트에 추가한다.
- `all_game_data` 리스트에 각 날짜의 경기 정보(날짜와 경기 시간들)를 딕셔너리 형태로 추가다.

### 3. 장소제외 날짜,시간, 팀명, 홈팀여부까지 크롤링 + 기존의 데이터와 비교 후 데이터 저장

- 전체 코드
    
    ```python
    from selenium import webdriver
    from selenium.webdriver.common.by import By
    from selenium.webdriver.support.ui import WebDriverWait
    from selenium.webdriver.support import expected_conditions as EC
    import json
    import os
    
    def setup_driver():
        options = webdriver.ChromeOptions()
        options.add_argument("--headless")  # 브라우저 창을 띄우지 않고 실행
        options.add_argument("--no-sandbox")
        options.add_argument("--disable-dev-shm-usage")
        driver = webdriver.Chrome(options=options)
        return driver
    
    def get_all_game_info(driver):
        all_game_data = []
    
        try:
            # 명시적 대기: 날짜 정보 요소가 로드될 때까지 대기
            date_elements = WebDriverWait(driver, 20).until(
                EC.presence_of_all_elements_located((By.CSS_SELECTOR, '.ScheduleLeagueType_title_area__3v4qt .ScheduleLeagueType_title__2Kalm'))
            )
    
            # 각 날짜의 경기 정보 수집
            for date_element in date_elements:
                game_date = date_element.text.strip()
                #print(f"Game Date: {game_date}")
    
                games_container = date_element.find_element(By.XPATH, '../../..')
                place_elements = games_container.find_elements(By.CSS_SELECTOR, '.MatchBox_item_content__3SGZf')
    
                game_details = []
                for index, place_element in enumerate(place_elements, start=1):
                    try:
                        details = place_element.text.strip().split('\n')
                        time = details[1] if len(details) > 1 else '팀 정보를 찾을 수 없습니다.'
                        teams = details[3] + ' vs ' + details[5] if len(details) > 5 else '팀 정보를 찾을 수 없습니다.'
    
                        # 홈팀 정보를 추출
                        if "홈" in details:
                            home_index = details.index("홈")
                            home_team = details[home_index - 1] if home_index - 1 >= 0 else '홈팀을 찾을 수 없습니다.'
                            away_team = details[3] if details[3] != home_team else details[5]
                            teams = f"{away_team} vs {home_team}"
                        else:
                            home_team = '홈팀을 찾을 수 없습니다.'
    
                        game_details.append(f"Game {index}: Time: {time}, Teams: {teams}, Home: {home_team}")
                    except Exception as e:
                        print(f"Error retrieving details for game {index} on {game_date}: {e}")
                        game_details.append(f"Game {index}: Time: 정보 없음, Teams: 정보 없음, Home: 정보 없음")
    
                all_game_data.append({
                    "date": game_date,
                    "details": game_details
                })
    
        except Exception as e:
            print(f"An error occurred while retrieving game info: {e}")
    
        return all_game_data
    
    def load_existing_data(file_path):
        if os.path.exists(file_path):
            with open(file_path, 'r', encoding='utf-8') as file:
                return json.load(file)
        return []
    
    def save_data(file_path, data):
        with open(file_path, 'w', encoding='utf-8') as file:
            json.dump(data, file, ensure_ascii=False, indent=4)
    
    def compare_and_update(existing_data, new_data):
        changes_made = False  # 변경 여부를 확인하는 플래그
        for new_item in new_data:
            found = False
            for existing_item in existing_data:
                if existing_item['date'] == new_item['date']:
                    if existing_item['details'] != new_item['details']:
                        print(f"업데이트 된 데이터: {existing_item['date']}")
                        print(f"이전 데이터: {existing_item['details']}")
                        print(f"새로운 데이터: {new_item['details']}")
                        existing_item['details'] = new_item['details']
                        changes_made = True
                    found = True
                    break
            if not found:
                print(f"추가된 새 데이터: {new_item['date']}")
                print(f"새로운 데이터: {new_item['details']}")
                existing_data.append(new_item)
                changes_made = True
        if not changes_made:
            print("변화된 데이터 없음")
        return changes_made, existing_data
    
    def main():
        url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-12'
        driver = setup_driver()
        driver.get(url)
    
        new_game_data = get_all_game_info(driver)
    
        driver.quit()
    
        file_path = 'game_schedule.json'
        existing_game_data = load_existing_data(file_path)
        changes_made, updated_game_data = compare_and_update(existing_game_data, new_game_data)
        
        if changes_made:
            save_data(file_path, updated_game_data)
            print("데이터 저장됨")
        else:
            print("저장할 데이터 없음")
    
        for data in updated_game_data:
            print(f"Game Date: {data['date']}")
            for game_detail in data['details']:
                print(game_detail)
    
    if __name__ == "__main__":
        main()
    
    ```
    

```python
def setup_driver():
    options = webdriver.ChromeOptions()
    options.add_argument("--headless")  # 브라우저 창을 띄우지 않고 실행
    #options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    driver = webdriver.Chrome(options=options)
    return driver
```

- **헤드리스 모드**: 크롤링 시 브라우저 창을 띄우지 않아서 서버 자원을 절약할 수 있다.
- **옵션 추가**: `-no-sandbox`, `-disable-dev-shm-usage`는 리눅스 환경에서의 안정성을 높여준다.
    - —no-sandbox:  크롬 브라우저의 샌드박스 모드 비활성화
        - 샌드박스 모드 : 브라우저가 외부 공격으로부터 보호되도록 하기 위해 사용되는 보안 메커니즘
        - Docker 컨테이너나 제한된 권한으로 실행되는 환경에서는 샌드박스 모드가 작동하지 않아 크롬 브라우저가 실행되지 않을 수 있다.
    - —disable-dev-shm-usage: 크롬 브라우저가 `/dev/shm` (공유 메모리 디렉터리) 대신 디스크를 사용하도록 강제한다.
        - /dev/shm: 리눅스에서 공유 메모리의 저장 위치로 사용되는 디렉토리, 일반적으로 크롬 브라우저는 빠른 메모리 접근을 위해 이 디렉토리 사용
        - 일부 환경 특히 Docker 컨테이너에서는 /dev/shm의 크기가 기본적으로 작게 설정되어 있어서 메모리 부족으로 인해 크래시 또는 성능이 저하될 수 있다.

```python
if "홈" in details:
                        home_index = details.index("홈")
                        home_team = details[home_index - 1] if home_index - 1 >= 0 else 'No home team found'
                        away_team = details[3] if details[3] != home_team else details[5]
                        teams = f"{away_team} vs {home_team}"
                    else:
                        home_team = 'No home team found'
```

- 크롤링한 경기 정보( detail) 리스트에 “홈”이란 단어가 포함되어 있는지 확인한다.
- “홈”이란 단어가 있다면, 홈팀 정보가 포함된 것으로 간주한다.
- “홈”이란 단어가 위치한 인덱스를 찾고 home_index변수에 저장한다.
- 홈팀 이름은 “홈”단어 앞에 위치해 잇으므로 home_index-1위치에 홈 이름이 있다.
- 리스트 범위 오류를 방지하기 위해 home_index-1이 0보다 크거나 같다면 이름 추출하고 그렇지 않다면 no home team found 출력
- 원정 팀이름은 보통 detail[3]에서 찾는데 만약 home팀이름과 같다면 detail[5]에서 찾는다.

```python
def load_existing_data(file_path):
    if os.path.exists(file_path):
        with open(file_path, 'r', encoding='utf-8') as file:
            return json.load(file)
    return []
```

- 파일 존재 여부 확인

```python
def save_data(file_path, data):
    with open(file_path, 'w', encoding='utf-8') as file:
        json.dump(data, file, ensure_ascii=False, indent=4)

```

- 데이터 저장: 데이터를 json 파일로 저장한다.

```python
def compare_and_update(existing_data, new_data):
    changes_made = False  # 변경 여부를 확인하는 플래그
    for new_item in new_data:
        found = False
        for existing_item in existing_data:
            if existing_item['date'] == new_item['date']:
                if existing_item['details'] != new_item['details']:
                    print(f"업데이트 된 데이터: {existing_item['date']}")
                    print(f"이전 데이터: {existing_item['details']}")
                    print(f"새로운 데이터: {new_item['details']}")
                    existing_item['details'] = new_item['details']
                    changes_made = True
                found = True
                break
        if not found:
            print(f"추가된 새 데이터: {new_item['date']}")
            print(f"새로운 데이터: {new_item['details']}")
            existing_data.append(new_item)
            changes_made = True
    if not changes_made:
        print("변화된 데이터 없음")
    return changes_made, existing_data

```

- 새 데이터와 기존 데이터를 비교하여 변경 사항을 업데이트한다.
- 변경 사항을 로그로 출력한다.
- 변경 사항이 있을때만 ‘save_data’함수를 호출한다.

```python
def main():
    url = 'https://m.sports.naver.com/kbaseball/schedule/index?category=kbo&date=2024-07-12'
    driver = setup_driver()
    driver.get(url)

    new_game_data = get_all_game_info(driver)

    driver.quit()

    file_path = 'game_schedule.json'
    existing_game_data = load_existing_data(file_path)
    changes_made, updated_game_data = compare_and_update(existing_game_data, new_game_data)
    
    if changes_made:
        save_data(file_path, updated_game_data)
        print("데이터 저장됨")
    else:
        print("저장할 데이터 없음")

    for data in updated_game_data:
        print(f"Game Date: {data['date']}")
        for game_detail in data['details']:
            print(game_detail)

if __name__ == "__main__":
    main()
```

- `compare_and_update` 함수의 반환값으로 `changes_made`를 받아서 변경 사항이 있는 경우에만 데이터를 저장하도록 조건문 추가.