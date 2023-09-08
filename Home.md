function add_custom_js() {
    echo '
    <script type="text/javascript">
        jQuery(document).ready(function($) {
            var seconds = 60; // Số giây cần đếm ngược
            var countdownInterval;
            var countdownStarted = false;

            function updateCountdown() {
                if (seconds > 0) {
                    seconds--;
                    $("#ma").text(seconds);
                } else {
                    clearInterval(countdownInterval); // Dừng bộ đếm khi hết thời gian
                    // Hiển thị mã đã đặt trước đó
                    $("#ma").text("của bạn là: 875925"); // Thay "123456" bằng mã thực tế
                }
            }

            function startCountdown() {
                countdownInterval = setInterval(updateCountdown, 1000); // Bắt đầu bộ đếm
            }

            function stopCountdown() {
                clearInterval(countdownInterval); // Dừng bộ đếm
            }

            function isElementInViewport(el) {
                var rect = el.getBoundingClientRect();
                return (
                    rect.top >= 0 &&
                    rect.left >= 0 &&
                    rect.bottom <= (window.innerHeight || document.documentElement.clientHeight) &&
                    rect.right <= (window.innerWidth || document.documentElement.clientWidth)
                );
            }

            function handleScroll() {
                if (isElementInViewport($("#footer")[0])) {
                    if (!countdownStarted) {
                        startCountdown();
                        countdownStarted = true;
                    }
                } else {
                    stopCountdown();
                    countdownStarted = false;
                }
            }

            // Bắt đầu bộ đếm khi trang web được tải
            handleScroll();
            $(window).on("scroll", handleScroll);
        });
    </script>';
}
add_action('wp_footer', 'add_custom_js');

function hien_thi_ma_voi_dem_thoi_gian_shortcode() {
    ob_start();
    echo '
    <div id="countdown">
        <p>Mã giải nén: <span id="ma">chờ 60s lấy mã</span></p>
    </div>';
    return ob_get_clean();
}
add_shortcode('hien_thi_ma_voi_dem_thoi_gian', 'hien_thi_ma_voi_dem_thoi_gian_shortcode');

ghi chú:
copy đoạn code trên dán vào file funtion.php của childtheme
Đổi mã cần hiển thị ở dòng: $("#ma").text("của bạn là: 875925")
thêm shortcode vào chỗ nào cần hiển thị: [hien_thi_ma_voi_dem_thoi_gian]
