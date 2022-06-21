    public static void main(String[] args) {
        Map<Integer, String> list = new HashMap<>();
        list.put(0, "0");
        list.put(1, "1");
        list.put(2, "2");
        list.put(3, "3");
        list.put(4, "4");

        Map<String, Integer> score = new HashMap<>();
        Scanner sc = new Scanner(System.in);
        for(int i = 0; i < list.size(); i++) {
            boolean result = false;
            System.out.println("请回答" + i);
            for (int j = 0; j < 5; j++) {
                String s = sc.nextLine();
                String[] s1 = s.split(" ");
                if (s1[1].equals(list.get(i))) {
                    System.out.println("回答正确，下一题");
                    if (score.containsKey(s1[0])) {
                        score.put(s1[0], score.get(s1[0]) + 1);
                    } else {
                        score.put(s1[0], 1);
                    }
                    result = true;
                    break;
                } else {
                    System.out.println("回答错误");
                }
            }
            if (!result) {
                System.out.println("5次还没回答正确，下一题");
            }
        }

        System.out.println("答题结束" + score);
    }