# **배경 (Background)**
## 프로젝트 목표
- 사용자 경험을 위한 공통 컴포넌트 제작
- 헤더 또는 모달 등 재사용을 고려한 UI 컴포넌트 설계
# **목표가 아닌 것 (Non-goals) (Optional)**
# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요

- 프레임워크 : Next.js - CSR+SSR 사용, OG품질 향상, 미들웨어 사용
- 전역상태관리 : Jotai - Atom 단위로 설계하여 적은 전역상태관리에 용이, 채팅 알림에 필요
- 서버상태관리 : TanStack Query - 캐싱과 데이터 동기화를 위해 사용, 명함 정보에 필요
- UI 컴포넌트 : Shadcn/ui - tailwind CSS와 조합이 좋으며, 공통 컴포넌트 UI에 적합
- 스타일링 : Tailwind CSS - 가벼운 번들 사이즈와 단일 목적 클래스 기반

## 주요 페이지 / 컴포넌트 구조

## **1. ModalPortal, Modal**

### **개요**

- ModalPortal과 Modal은 애플리케이션 전반에서 재사용되는 공통 모달 UI 컴포넌트
- 공통 도메인 문서에서는 모달의 레이어 분리, 크기 유형, 기본 레이아웃 구조를 제공
- 모달의 실제 의미와 콘텐츠는 도메인 별 컴포넌트에서 주입

### **역할**

- **ModalPortal**
    - createPortal을 사용하여 모달을 루트 DOM 계층에 렌더링
    - 페이지 레이아웃 및 stacking context와 독립적인 모달 표현
- **Modal**
    - 모달의 기본 컨테이너 역할
    - 모달 크기 및 타입에 따른 레이아웃 제공
    - 배경 클릭 및 닫기 액션 처리

### **Modal 종류 (Type)**

공통 모달은 다음과 같은 종류로 용도에 맞게 활용된다.

1. **Text Modal**
    - 단순 텍스트 또는 안내 메시지를 표시하는 모달
        - ex) 이용약관, 개인정보처리 방침
    - 버튼이 없거나 단일 닫기 액션만 포함
2. **Action Modal**
    - 버튼이 포함된 모달
        - ex) 명함 생성 동의, 탈퇴 또는 로그아웃 동의
    - 사용자에게 선택을 요구하는 구조
    - 버튼의 개수와 동작 로직은 도메인에서 결정
3. **Calendar Modal**
    - 날짜 또는 기간 입력을 위한 모달
    - 달력 UI를 내부 콘텐츠로 주입받아 렌더링

### **모달 디자인 유형 (Layout Variant)**

1. **Full Screen Modal**
    - 화면 전체를 덮는 형태
    - 모바일 환경에서의 집중도 높은 입력 또는 상세 화면에 적합
    - 적용 페이지 → 설정 페이지, 육각차트 페이지
2. **Centered Modal**
    - 약 400 × 300 크기의 중앙 정렬 모달
    - 배경은 불투명도 50%의 검정 오버레이 사용
    - 적용 페이지 → 명함 정보 수정 페이지, OCR 페이지, AI 명함 생성 페이지, 명함 목록 페이지

### **Props & Interface**

```tsx
type ModalPortalProps = {
	children: React.ReactNode;
};
```

```tsx
type ModalProps = {
	children: React.ReactNode;
	onClose: () => void;
	variant?: 'fullscreen' | 'centered';
};
```

- **children**
    
    모달 내부에 표시될 콘텐츠
    
- **onClose**
    
    모달 닫기 콜백
    
- **variant**
    
    모달 레이아웃 유형
    
### **사용 예시 (Usage)**

```tsx
{isModalOpen && (
	<ModalPortal>
		<Modal variant="centered" onClose={handleClose}>
			<Calendar />
		</Modal>
	</ModalPortal>
)}
```

## **2. Header (PageHeader)**

### **개요**

- Header는 페이지 상단에 위치하는 공통 레이아웃 컴포넌트
- 페이지 이동을 위한 기본 네비게이션과 필요 시 보조 액션 영역을 제공

### **역할**

- 페이지 상단 고정 영역 제공
- 좌측 영역에 기본 네비게이션 버튼 제공
- 우측 영역에 보조 액션 영역 제공

### **헤더 구성 항목**

- Left 영역
    - X 버튼(닫기 버튼) 기본 제공
    - 클릭 시 이전 페이지로 이동하는 역할
- Right 영역
    - 기본적으로 비어 있음
    - 필요 시 아이콘 버튼 또는 메뉴 버튼 삽입 가능

### **Props & Interface**

```tsx
type PageHeaderProps = {
	title: string;
	left?: React.ReactNode;
	right?: React.ReactNode;
};
```

### **사용 예시 (Usage)**

```tsx
<PageHeader
  title="명함 상세"
  left={<IconButton icon="close" onClick={handleBack} />}
  right={<IconButton icon="menu" />}
/>
```

## **3. Form UI (TextInput 중심)**

### **개요**

- 입력 폼은 개별 컴포넌트가 아닌 Form 단위의 공통 UI 구성 요소로 관리
- 폼 상태 관리는 react-hook-form을 기반으로 관리
- 공통 컴포넌트는 입력 구조와 상태 표현만 담당

### **구성 컴포넌트**

### **Button**

- shadcn/ui 기반
- 선택 버튼, 제출 버튼 등 다양한 액션에 사용
- 폼 유효성 상태에 따른 활성/비활성 처리 가능

```tsx
type ButtonProps = {
variant?: 'primary' | 'secondary' | 'ghost';
disabled?: boolean;
};
```

### **Input**

- 텍스트 입력 필드
- 폼 유효성 검사와 연동
- 에러 상태 시 시각적 피드백 제공

### **Textarea**

- 다중 텍스트 입력 필드
- 최대 글자 수 제한 가능
- helper text를 통한 에러 메시지 노출

### **Form 관련 컴포넌트**

react-hook-form과 결합된 공통 폼 구조 제공

- Form
- FormField
- FormItem
- FormLabel
- FormMessage

```tsx
<Form>
	<FormField>
		<FormLabel>이름</FormLabel>
		<TextInput />
		<FormMessage />
	</FormField>
</Form>
```

### **Floating Action Button (FAB)**

- 화면 하단에 고정된 플로팅 버튼
- 명함 목록 페이지 등에서 주요 액션 진입점으로 사용
- 클릭 시 드롭다운으로 동작
- 단일 명함, 내 명함 페이지에는 아이콘 버튼이 플로팅 버튼으로 동작

```tsx
type FABProps = {
onClick: () => void;
};
```

### **IconButton**

- 아이콘 기반의 공통 버튼
- 텍스트 없이 빠른 액션 제공
- 채팅, 공유, 프로필 등 다양한 도메인에서 사용 가능

## **4. BottomNavigationBar**

### **개요**

- BottomNavigationBar는 특정 레이아웃에서 사용되는 하단 네비게이션 컴포넌트
- 단일 명함 페이지 또는 내 명함 페이지 하단에 고정되어 페이지 이동을 위한 구조 제공

### **역할**

- 하단 고정 네비게이션 영역 제공
- 아이콘 또는 버튼 기반 메뉴 배치
- 선택된 메뉴 상태 표현

### **구성**

- 좌측 영역
- 중앙 영역
- 우측 영역

각 영역에 어떤 콘텐츠를 배치할지는 도메인에서 결정한다.

### **Props & Interface**

```tsx
type BottomNavigationBarProps = {
children: React.ReactNode;
};
```

### **사용 예시 (Usage)**

```tsx
<BottomNavigationBar>
	<IconButton icon="info" />
	<IconButton icon="chart" />
	<IconButton icon="review" />
</BottomNavigationBar>
```
# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**