import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Problem> list = new ArrayList<>();
        list.add(new Problem("问题3", "3", "提示3"));
        list.add(new Problem("问题5", "5", "提示5"));
        list.add(new Problem("问题2", "2", "提示2"));
        list.add(new Problem("问题1", "1", "提示1"));
        list.add(new Problem("问题4", "4", "提示4"));

        Map<String, Integer> score = new HashMap<>();
        Scanner sc = new Scanner(System.in);
        for(int i = 0; i < list.size(); i++) {
            boolean result = false;
            System.out.println("第" + i + "题：" + list.get(i).title);
            int j = 0;
            while (j < 5) {
                String s = sc.nextLine();
                String[] s1 = s.split(" ");
                if (s1[1].equals("提示")) {
                    System.out.println(list.get(i).hints);
                } else if (s1[1].equals(list.get(i).answer)) {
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
                    j++;
                }
            }
            if (!result) {
                System.out.println("5次还没回答正确，正确答案是：" + list.get(i).answer + "，下一题");
            }
        }
        System.out.println("答题结束" + score);
    }
}

class Problem {
    public String title;
    public String answer;
    public String hints;

    public Problem(String title, String answer, String hints) {
        this.title = title;
        this.answer = answer;
        this.hints = hints;
    }
}