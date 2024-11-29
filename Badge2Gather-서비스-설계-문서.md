### **Badge2Gather 서비스 설계 문서**

---

### **서비스 개요**
Badge2Gather는 사용자의 기여를 인증하고 관리하는 커뮤니티 플랫폼입니다. 이 설계는 **GraphQL API**, **DynamoDB**, **S3**를 기반으로 **마이크로서비스 아키텍처**를 통해 구축됩니다. **Amplify Gen2**를 활용해 확장성과 유지보수를 고려한 서비스를 제공합니다.

---

### **주요 서비스 및 아키텍처**

#### 1. **권한 관리 서비스 (AuthZ Service)**

- **기능:** 
  - 사용자 인증 후 권한(Role) 기반 접근 제어.
  - 사용자 권한을 JWT 토큰 기반으로 관리.
  
- **구성 요소:**
  - **DynamoDB Table:** `PermissionsTable`
    ```plaintext
    Partition Key: userId (STRING)
    Sort Key: resourceId (STRING) // 커뮤니티, 그룹, 뱃지 ID
    Attributes:
      roles (LIST<STRING>) // ["CommunityOwner", "GroupOwner", "BadgeManager"]
    ```

  - **GraphQL Schema:**
    ```graphql
    type Permission {
      userId: ID!
      resourceId: ID! # communityId, groupId, badgeId
      roles: [String!]!
    }
    ```

  - **역할 정의:**
    - CommunityOwner: 커뮤니티 및 하위 리소스 관리.
    - GroupOwner: 특정 그룹 관리.
    - BadgeManager: 특정 뱃지 관리.
  
- **주요 Mutation:**
  ```graphql
  mutation AssignRole($userId: ID!, $resourceId: ID!, $roles: [String!]!) {
    assignRole(userId: $userId, resourceId: $resourceId, roles: $roles)
  }
  ```

---

#### 2. **커뮤니티 관리 서비스**

- **기능:**
  - 커뮤니티 생성 요청 및 승인.
  - 커뮤니티 오너 추가 및 관리.
  - 사용자 초대 및 권한 부여.

- **구성 요소:**
  - **DynamoDB Table:** `CommunitiesTable`
    ```plaintext
    Partition Key: communityId (STRING)
    Attributes:
      name (STRING)
      description (STRING)
      ownerId (STRING) # 커뮤니티 생성자
      status (STRING) # PENDING, APPROVED
    ```

  - **GraphQL Schema:**
    ```graphql
    type Community {
      communityId: ID!
      name: String!
      description: String
      ownerId: ID!
      status: String! # PENDING, APPROVED
    }
    input CreateCommunityInput {
      name: String!
      description: String
    }
    type Mutation {
      requestCommunityCreation(input: CreateCommunityInput!): Community
      approveCommunity(communityId: ID!): Community
      inviteUserToCommunity(communityId: ID!, email: String!): Boolean
    }
    ```

  - **S3:** 초대 이메일 템플릿 저장.

---

#### 3. **그룹 관리 서비스**

- **기능:**
  - 커뮤니티 하위 그룹 생성 및 관리.
  - 그룹 오너 지정 및 관리.

- **구성 요소:**
  - **DynamoDB Table:** `GroupsTable`
    ```plaintext
    Partition Key: groupId (STRING)
    Sort Key: communityId (STRING)
    Attributes:
      name (STRING)
      description (STRING)
      iconUrl (STRING)
      ownerId (STRING)
    ```

  - **GraphQL Schema:**
    ```graphql
    type Group {
      groupId: ID!
      communityId: ID!
      name: String!
      description: String
      iconUrl: String
      ownerId: ID!
    }
    input CreateGroupInput {
      communityId: ID!
      name: String!
      description: String
      iconUrl: String
    }
    type Mutation {
      createGroup(input: CreateGroupInput!): Group
      approveGroup(groupId: ID!): Group
    }
    ```

---

#### 4. **뱃지 관리 서비스**

- **기능:**
  - 커뮤니티 및 그룹 내 뱃지 생성.
  - 뱃지 소유자 관리.

- **구성 요소:**
  - **DynamoDB Table:** `BadgesTable`
    ```plaintext
    Partition Key: badgeId (STRING)
    Sort Key: resourceId (STRING) // 커뮤니티 또는 그룹 ID
    Attributes:
      name (STRING)
      description (STRING)
      iconUrl (STRING)
      ownerId (STRING)
    ```

  - **GraphQL Schema:**
    ```graphql
    type Badge {
      badgeId: ID!
      resourceId: ID! # communityId or groupId
      name: String!
      description: String
      iconUrl: String
      ownerId: ID!
    }
    input CreateBadgeInput {
      resourceId: ID!
      name: String!
      description: String
      iconUrl: String
    }
    type Mutation {
      createBadge(input: CreateBadgeInput!): Badge
      assignBadgeToUser(badgeId: ID!, userId: ID!): Boolean
    }
    ```

  - **S3:** 뱃지 이미지 저장.

---

### **서비스 통합**

#### **GraphQL API Gateway**
- GraphQL은 모든 마이크로서비스에서 단일 API 엔드포인트로 데이터를 제공.
- 각 마이크로서비스는 자체 GraphQL Schema를 정의하고, Amplify에서 API를 통합.

#### **Amplify Auth Integration**
- Amplify의 Cognito를 사용해 사용자 인증.
- JWT 토큰에서 사용자 ID를 추출하여 권한 서비스와 통합.

#### **S3를 활용한 파일 저장**
- 뱃지와 그룹 아이콘 이미지는 S3에 저장.
- S3 버킷의 접근 정책은 권한 서비스와 통합.

---

### **데이터 흐름**

1. **커뮤니티 생성 요청 및 승인**
   1. 사용자가 `requestCommunityCreation` 호출 → DynamoDB에 `status: PENDING` 상태로 저장.
   2. 운영자가 `approveCommunity` 호출 → 상태를 `APPROVED`로 변경, 요청자를 CommunityOwner로 등록.

2. **그룹 생성**
   1. 커뮤니티 오너가 `createGroup` 호출 → 그룹 데이터와 소유자 정보 저장.

3. **뱃지 생성**
   1. 커뮤니티 또는 그룹 오너가 `createBadge` 호출 → 뱃지 데이터 DynamoDB에 저장.
   2. 이미지는 S3에 저장 후 URL을 DynamoDB에 기록.

4. **권한 확인**
   1. API 요청 시 JWT 토큰에서 사용자 ID 확인.
   2. `PermissionsTable`에서 권한 확인 후 요청 처리.

---

### **확장성 및 유지보수**

- **서버리스 확장성:** DynamoDB와 Amplify 기반 아키텍처로 사용량 증가에 따른 자동 확장 가능.
- **멀티테넌트 지원:** 각 커뮤니티를 테넌트로 분리해 관리 가능.
- **확장 가능한 권한 체계:** 권한 유형(Role)을 추가하여 새로운 시나리오에 대응.

---

이 설계는 Badge2Gather의 기능과 요구사항을 충족하며, Amplify Gen2의 강점을 활용해 효율적으로 구현될 수 있습니다.