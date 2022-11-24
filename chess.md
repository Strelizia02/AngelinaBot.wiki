```java
class Defenders extends Chess {

    public Defenders(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '士';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        if (order != '四' && order != '五' && order != '六') {
            return new Info(false, "越界了");
        }

        if (isRed) {
            yi = y + 1;
            xi = 9 - step;
        } else {
            yi = y - 1;
            xi = step - 1;
        }

        if (yi < 7 && yi > 2) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        if (order != '四' && order != '五' && order != '六') {
            return new Info(false, "越界了");
        }

        if (isRed) {
            yi = y - 1;
            xi = 9 - step;
        } else {
            yi = y + 1;
            xi = step - 1;
        }

        if (yi < 0 || yi > 9) {
            return new Info(false, "越界了");
        }

            Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "士不能平移");
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "士";
        } else {
            return "仕";
        }
    }
}

class Marshal extends Chess {

    public Marshal(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '帅';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        //未来的地址
        int yi;
        if (order != '一') {
            int step = Board.getIntByCh(order);
            Chess eat;
            if (isRed) {
                eat = board[x][y + step];
            } else {
                eat = board[x][y - step];
            }

            if (eat == null || eat.name != '帅' || eat.isRed == isRed) {
                return new Info(false, "只能走一步");
            } else {
                if (isRed) {
                    yi = y + step;
                } else {
                    yi = y - step;
                }
            }
        } else {
            if (isRed) {
                yi = y + 1;
            } else {
                yi = y - 1;
            }
        }

        if ((yi > 2 && yi < 7) || yi > 9 || yi < 0) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, x, yi);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        if (order != '一') {
            return new Info(false, "只能走一步");
        }
        //未来的地址
        int yi;
        if (isRed) {
            yi = y - 1;
        } else {
            yi = y + 1;
        }

        if ((yi > 2 && yi < 7) || yi > 9 || yi < 0) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, x, yi);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }
        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }
        if (x - xi != 1 && x - xi != -1) {
            return new Info(false, "只能走一步");
        }

        if (!(xi >= 3 && xi <= 5)) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, xi, y);
        if (info.b) {
            board[xi][y] = this;
            board[x][y] = null;
            x = xi;
        }
        return info;
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX && starY == endY) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        if (board[endX][endY] != null && board[endX][endY].name == '帅' && board[endX][endY].isRed != isRed) {
            int max = endY;
            int min = starY;
            if (starY > endY) {
                max = starY;
                min = endY;
            }
            for (int j = min + 1; j < max; j++) {
                if (board[starX][j] != null) {
                    return new Info(false, "有阻挡");
                }
            }
            return new Info(true, "将帅会晤");
        }
        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "帅";
        } else {
            return "将";
        }
    }
}

class Horse extends Chess {

    public Horse(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '马';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        int up = 1;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
            up = -1;
        }

        if (x - xi == 1) {
            yi = y + 2 * up;
        } else if (x - xi == -1) {
            yi = y + 2 * up;
        } else if (x - xi == 2) {
            yi = y + up;
        } else if (x - xi == -2) {
            yi = y + up;
        } else {
            return new Info(false, "马走日");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        int step = Board.getIntByCh(order);
        //未来的地址
        int yi;
        int xi;
        int up = -1;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
            up = 1;
        }

        if (x - xi == 1) {
            yi = y + 2 * up;
        } else if (x - xi == -1) {
            yi = y + 2 * up;
        } else if (x - xi == 2) {
            yi = y + up;
        } else if (x - xi == -2) {
            yi = y + up;
        } else {
            return new Info(false, "马走日");
        }

        Info info = isUnblocked(board, x, y, xi, yi);
        if (info.b) {
            board[xi][yi] = this;
            board[x][y] = null;
            y = yi;
            x = xi;
        }
        return info;
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "马没有平移");
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX && starY == endY) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (starX - endX == 2) {
            //横着左跳
            if (board[starX - 1][starY] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starX - endX == -2) {
            //横着右跳
            if (board[starX + 1][starY] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starY - endY == -2) {
            //竖着上跳
            if (board[starX][starY + 1] != null) {
                return new Info(false, "有阻挡");
            }
        } else if (starY - endY == 2) {
            //竖着下跳
            if (board[starX][starY - 1] != null) {
                return new Info(false, "有阻挡");
            }
        }


        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }
        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "马";
        } else {
            return "馬";
        }
    }
}

class Soldier extends Chess {

    public Soldier(boolean isRed, int x, int y) {
        this.isRed = isRed;
        this.x = x;
        this.y = y;
        this.name = '兵';
    }

    @Override
    public Info forward(Chess[][] board, boolean isRed, char order) {
        //未来的地址
        int yi;
        if (order != '一') {
            return new Info(false, "只能走一步");
        }

        if (isRed) {
            yi = y + 1;
        } else {
            yi = y - 1;
        }

        if (yi > 9 || yi < 0) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, x, yi);
        if (info.b) {
            board[x][yi] = this;
            board[x][y] = null;
            y = yi;
        }
        return info;
    }

    @Override
    public Info back(Chess[][] board, boolean isRed, char order) {
        return new Info(false, "不能后退");
    }

    @Override
    public Info lateral(Chess[][] board, boolean isRed, char order) {
        if (isRed && y < 5 || !isRed && y > 4) {
            return new Info(false, "没过河不能平移");
        }
        int step = Board.getIntByCh(order);
        //未来的地址
        int xi;
        if (isRed) {
            xi = 9 - step;
        } else {
            xi = step - 1;
        }

        if (x - xi != 1 && x - xi != -1) {
            return new Info(false, "只能走一步");
        }

        if (!(xi >= 0 && xi <= 9)) {
            return new Info(false, "越界了");
        }

        Info info = isUnblocked(board, x, y, xi, y);
        if (info.b) {
            board[xi][y] = this;
            board[x][y] = null;
            x = xi;
        }
        return info;
    }

    @Override
    public Info isUnblocked(Chess[][] board, int starX, int starY, int endX, int endY) {
        if (starX == endX && starY == endY) {
            return new Info(false, "您搁着原地踏步？");
        }

        if (board[endX][endY] != null && board[endX][endY].isRed == this.isRed) {
            return new Info(false, "你不能吃自己的子");
        }

        return new Info(true, "可行");
    }

    @Override
    public String toString() {
        if (isRed) {
            return "兵";
        } else {
            return "卒";
        }
    }
}
```