# 문제 상황

swagger 세팅 과정에서 응답에 대한 문서화를 하기 위해 커스텀 데코레이터를 구현하였습니다.

성공 응답, 에러 응답에 대해 데코레이터를 만들어 이를 controller에서 사용하면서 쉽게 문서화를 할 수 있도록 구현했습니다.

그런데 발생한 문제상황이, 프로젝트에서는 **같은 에러 응답 코드에 대해 여러개의 에러 상황들이 있는데 해당 에러들이 모두 스웨거에 표시가 안되는 문제**가 있었습니다.

해당 문제를 해결하기 위해 에러 응답 데코레이터를 수정해야 했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b15bb60d-c1d2-4de0-b86e-947d5adedb99/7374f69e-ef37-4205-80fe-bc65f1610424/image.png)

> 400 code에 대해 bad request, user not found 에러가 등록되어있음에도 하나만 보이는 모습
> 

# 해결 과정

## 기존 코드

```tsx
const createErrorResponseClass = (options: ErrorStatus) => {
  class ErrorResponse {
    @ApiProperty({ example: options.code || 500 })
    code: number;

    @ApiProperty({ example: options.status || 'COMMON_5000' })
    status: string;

    @ApiProperty({ example: options.message || '실패' })
    message: string;
  }

  return ErrorResponse;
};

export const ApiErrorResponse = (options: ErrorStatus) => {
  const ErrorResponse = createErrorResponseClass(options);
  
  return applyDecorators(
    ApiExtraModels(ErrorResponse),
    ApiResponse({
      description: options.message || '실패',
      status: options.code,
      schema: {
        allOf: [{ $ref: getSchemaPath(ErrorResponse) }],
      },
    }),
  );
};
```

기존 코드에서는 하나의 에러 코드에 하나의 에러 상황만 스웨거에서 표현할 수 있었습니다. 해당 코드로는 같은 에러 코드에 대한 여러 에러 상황을 표현할 수가 없었습니다.

개선하고자 하는 방향은 아래와 같습니다.

> 같은 에러 코드에 대해 여러 에러 상황을 표시할 수 있어야 함
각 에러 상황별로 구분된 예시를 제공해야 함
> 

## 수정한 코드

찾아보니 스웨거에서 하나의 코드에 대해 여러개의 에러 상황을 표시하기 위해서는 드롭 다운 형식으로 에러 상황을 구분하는 방법을 적용할 수 있었습니다.

해당 방법을 적용하기 위해서는 ApiResponse에서 `content` 라는 속성과, `examples`라는 속성을 사용해야 했습니다.

```tsx
const createErrorResponseClass = () => {
  class ErrorResponse {
    @ApiProperty()
    code: number;

    @ApiProperty()
    status: string;

    @ApiProperty()
    message: string;
  }

  return ErrorResponse;
};

export const ApiErrorResponse = (errorCode: number, ...optionsList: ErrorStatus[]) => {
  const ErrorResponse = createErrorResponseClass();

  const examples = optionsList.reduce((acc, options) => {
    acc[options.status] = {
      summary: options.status,
      value: {
        code: options.code,
        status: options.status,
        message: options.message,
      },
      description: options.message,
    };
    return acc;
  }, {} as Record<string, unknown>);

  return applyDecorators(
    ApiExtraModels(ErrorResponse),
    ApiResponse({
      description: `${errorCode}코드 에러`,
      status: errorCode,
      content: {
        'application/json': {
          schema: {
            allOf: [{ $ref: getSchemaPath(ErrorResponse) }],
          },
          examples,
        },
      },
    }),
  );
};

```

- 매개변수로 에러 코드와, ErrorStatus들을 받을 수 있도록 변경했습니다.
- 각 에러 상황에 맞게 스웨거에 표시될 수 있도록 `example`을 개선하였습니다.
    - 기존에 ErrorResponse 클래스에 명시되어 있던것을 모두 제거해주었습니다
    - 매개변수로 받는 여러개의 ErrorStatus들에 대해 `example` 배열을 반환하도록 구현했습니다
    - example에는 summary, value, description을 추가하여 에러 상황들을 구분해주었습니다.
- `schema` 속성으로 정의되어 있던 ApiResponse에서 `content` 속성을 사용하여 예시 표현을 드롭다운으로 할 수 있도록 개선하였습니다.
    - `content`의 `examples` 속성에 앞서 만들어둔 example 배열을 넣어주었습니다.

## 사용 예시

```tsx
@ApiErrorResponse(400, ErrorStatus.USER_NOT_FOUND, ErrorStatus.BAD_REQUEST)
@ApiErrorResponse(500, ErrorStatus.INTERNER_SERVER_ERROR)
async test() {
  return SuccessStatus.OK({ id: 1, name: '희선' });
}
```

컨트롤러에서 위와 같이 **응답 코드를 첫번째 파라미터**로, 두**번째 파라미터 부터 프로젝트에서 사용하는 ErrorStatus**를 넣어주어 사용 가능합니다.

### 결과

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b15bb60d-c1d2-4de0-b86e-947d5adedb99/37b6c0a2-ef33-4201-9ace-5bbd4dbe6f87/image.png)