服务端实现:ChatServerHandler
客户端实现：ChatClientHandler
测试代码：

`public static void main(String[] args) {
        ChatMessageDto dto = new ChatMessageDto();
        dto.setMessage("你好啊！！");

        User user = new User();
        user.setAccount(RandomUtil.randomString(3));
        user.setUsername("李四");
        user.setId(1);
        BeanUtil.beanToMap(user);
        String token = JwtUtils.createToken(BeanUtil.beanToMap(user));
        dto.setToken(token);
        ChatHttpClient chatHttpClient = new ChatHttpClient();
        Channel channel = chatHttpClient.sendMsg(dto);
        while (true) {
            Scanner reader = new Scanner(System.in);
            String next = reader.next();
            dto.setMessage(next);
            chatHttpClient.sendMsg(dto);
        }
    }`